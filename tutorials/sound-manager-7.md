# WL4 Sound Manager from Zero, Part 7: MPlay Compiler Reference

`SoundMPlayCompiler` compiles a complete MPlay `.s` source into a song binary. It uses the configured `arm-none-eabi-as/ld/objcopy` toolchain, the same one the Sound Manager uses on Save.

It is a **source-level front end**, not a general GAS replacement. It does not optimize the music.

---

## 1. What it does

- Reads a MPlay `.s` file.
- Replaces `.include "MPlayDef.s"` or `.include "MPlayCompat.s"` with WL4Editor's built-in clean-room constants.
- Allows standard MPlay instruction names.
- Checks a declared `NumTrks` is in 1..16.
- Compiles with ARM EABI.
- Rejects output larger than 64 KB.
- Uses a song source with no project metadata comments; project metadata lives in the project manifest and the Sound Manager.
- Generated vanilla sources may contain `@ bar` comments; they are ignored by the compiler.

It does **not**:

- generate `PATT`/`PEND` compression;
- generate `REPT`;
- merge waits;
- reorder notes;
- infer loops;
- compress running status;
- move a header that is at the end of the source.

If you want a pattern, repeat, or loop, write the MPlay construct explicitly.

---

## 2. Command line

From the release directory:

```bat
WL4Editor.exe --sound-compile input.s output.bin [dataAddress]
```

| Argument | Meaning |
|---|---|
| `input.s` | complete MPlay source |
| `output.bin` | compiled song chunk payload |
| `dataAddress` | optional ROM file offset used for GBA pointers; `0x0` for a standalone test |

Example:

```bat
WL4Editor.exe --sound-compile song.s song.bin 0x78F97C
```

The EABI path must already be configured in the Patch Manager. The compiler uses the same setting as a normal Sound Manager Save.

---

## 3. Required source layout

The source must be a complete song:

- `.section .text` or `.text`;
- `.align 2`;
- a song header at the beginning of `.text`;
- one or more track labels;
- the track data;
- `FINE` at the end of each track.

The Sound Manager's exports already follow this layout.

A raw `mid2agb` output with `.section .rodata` and the header at the end is normalized when the header block is structurally valid. The normalizer moves only the header block; it does not rewrite track bytes.

---

## 4. Header

The song header is 8 bytes followed by one 32-bit pointer per track:

```asm
song:
.byte 1          @ NumTrks
.byte 0
.byte 0          @ Priority
.byte 0          @ Reverb
.word 0          @ Bank pointer placeholder
.word track0
```

`NumTrks` must be 1..16. The bank pointer is filled by the Sound Manager when the song is saved into a project.

---

## 5. Symbolic constants

A generated song starts with:

```asm
.include "MPlayCompat.s"
```

Known commands use readable forms:

```asm
.byte KEYSH, 0              @ raw: 0XBC, 0X00
.byte TEMPO, 75             @ raw: 0XBB, 0X4B
.byte VOICE, 0              @ raw: 0XBD, 0X00
.byte PAN, c_v              @ raw: 0XBF, 0X40
.byte N01, 0X3C, 0X64       @ raw: 0XD0, 0X3C, 0X64
.byte W03                    @ raw: 0X83
```

Running-status notes and commands are decoded into explicit rows with an omitted-command comment:

```asm
.byte N01, 0X37, 0X34
    @ running status: opcode omitted; raw args: 0X37, 0X34
```

Only genuinely unknown or ambiguous bytes remain raw fallback.

`MPlayCompat.s` is copied to `base/songs/MPlayCompat.s` in the exported project, so a GBA developer can assemble the same sources outside WL4Editor.

---

## 6. Control flow and song state

| Constant | Meaning |
|---|---|
| `FINE` | End the track. The engine does not continue past this point. |
| `GOTO` | Unconditional absolute jump; the `.word` after it is the target. |
| `PATT` | Call a pattern/subroutine; it runs until the matching `PEND`. |
| `PEND` | Return from a `PATT` call. |
| `REPT` | Repeat a block; follow with a count byte and an absolute pointer. |
| `MEMACC` | Memory arithmetic/branch; operation, address and data bytes. |
| `PRIO` | Track priority, 0..127. |
| `TEMPO` | Tempo in BPM/2, the engine's tempo unit. |
| `KEYSH` | Key shift / transpose in semitones. |

---

## 7. Voice and channel parameters

| Constant | Meaning |
|---|---|
| `VOICE` | Select a Program (instrument) number. |
| `VOL` | Track volume. |
| `PAN` | Stereo panpot; `c_v` is center. |
| `BEND` | Pitch bend; `c_v` is center. |
| `BENDR` | Pitch-bend range. |
| `LFOS` | LFO speed. |
| `LFODL` | LFO delay. |
| `MOD` | Modulation depth. |
| `MODT` | Modulation type: `mod_vib`, `mod_tre` or `mod_pan`. |
| `TUNE` | Micro tuning; `c_v` is center. |
| `XCMD` | Extended command; subcommand and operand. |
| `xIECV` | `XCMD` subcommand: echo volume. |
| `xIECL` | `XCMD` subcommand: echo length. |
| `EOT` | End a tied note. |
| `TIE` | Start a tied note; the next note continues the tie. |

---

## 8. Waits and notes

`W00..W96` wait for the suffix number of MPlay ticks.

`N01..N96` start a note with that duration, followed by key and velocity bytes (and an optional gate/extra byte depending on the command).

The suffix is a **duration**, not the constant value. The constants themselves are consecutive opcodes. MPlay only names the entries of its duration table:

```text
W00..W24, W28, W30, W32, W36, W40, W42, W44, W48,
W52, W54, W56, W60, W64, W66, W68, W72, W76, W78,
W80, W84, W88, W90, W92, W96
```

So:

- after `W24`, the next supported duration is `W28`; 25, 26 and 27 have no name;
- `W30` and `W32` exist, but 29 and 31 do not;
- the same pattern repeats at 36, 40, 42, 44, 48, ...;
- `N90`, `N92` and `N96` exist, while `N91`, `N93`, `N94` and `N95` do not.

The bytes still form a dense sequence. Only the symbolic names are sparse. `N90` is not "the 90th byte after N01"; it is the duration-90 entry in the same table used by `W90`.

---

## 9. Operand aliases

| Constant | Meaning |
|---|---|
| `mxv` | Maximum 7-bit MIDI value, `0x7F`. |
| `c_v` | Center value for `PAN`, `BEND`, `TUNE`, `0x40`. |
| `CnM2..Gn8` | Chromatic note-key aliases, values 0..127. |
| `v000..v127` | Dense velocity aliases; one comment covers the block. |
| `gtp1..gtp3` | Gate-time percentage aliases. |
| `mod_vib`, `mod_tre`, `mod_pan` | `MODT` modulation types. |
| `mem_set`, `mem_add`, `mem_sub`, `mem_mem_set`, `mem_mem_add`, `mem_mem_sub` | `MEMACC` arithmetic. |
| `mem_beq`, `mem_bne`, `mem_bhi`, `mem_bhs`, `mem_bls`, `mem_blo` | `MEMACC` conditional branches. |
| `mem_mem_beq`, `mem_mem_bne`, `mem_mem_bhi`, `mem_mem_bhs`, `mem_mem_bls`, `mem_mem_blo` | Memory-to-memory conditional branches. |
| `reverb_set` | Song reverb flag value. |
| `PAM` | Alias for `PAN`. |

---

## 10. PATT, REPT and MEMACC

They are compiled exactly as written:

```asm
.byte PATT
.word pattern

.byte PEND

.byte REPT, 2
.word pattern

.byte MEMACC, mem_set, 0, 0
.byte XCMD, xIECV, 0
```

The compiler does not decide whether they are smaller or safer than an expanded track. That is the author's decision.

---

## 11. Limits

- Header detection is structural; ambiguous or numeric-pointer layouts are rejected.
- A valid header at the end or in `.section .rodata` is moved to the start of `.text`.
- The compiler does not read song project metadata; name, bank, `ms` and `me` are not in the `.s`.
- No Nintendo `MPlayDef.s` is distributed with WL4Editor.
- The compiler does not accept every arbitrary GAS macro or expression; it is a controlled subset for MPlay song sources.
- No automatic optimization.

---

## 12. Why not use GCC optimization?

GCC/GAS optimizes machine code and sections, not MPlay event semantics. A repeated drum bar, a `PATT` subroutine, a `REPT`, or a `GOTO` loop must be encoded explicitly in the source. The compiler preserves the source order and does not invent such constructs.

---

Back to [Part 6](tutorials.html#sound-manager-6.md) or [Part 5](tutorials.html#sound-manager-5.md).
