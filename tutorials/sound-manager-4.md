# WL4 Sound Manager from Zero, Part 4: Replacing Song 672 with a MIDI

---

This is the worked example that the previous three chapters were building toward.

The target is the first door of **Entry Passage / Hall of Hieroglyph**. Its BGM id is **672** (`MusicBgmN00Tutorial`, bank 3, GeneralMusic). We will replace it with a sample MIDI.

The important discovery is:

> The current Sound Manager cannot import a MIDI directly. It imports its own MPlay `.s` format. A MIDI must first be converted to M4A track data with `mid2agb` (or Sappy), then adapted to the Sound Manager `.s` layout.

This chapter shows the path that actually worked, including the parts that are easy to get wrong.

---

## 1. What you need

| Tool | Purpose |
|---|---|
| WL4Editor with Sound Manager | export/import/save |
| A `mid2agb`-compatible compiler | MIDI → M4A `.s` |
| ARM EABI | Sound Manager assembles `.s` with `arm-none-eabi-as/ld/objcopy` |
| MuseScore | inspect/preview the MIDI (optional) |
| mGBA or BizHawk | final in-game listen (human step) |
| Polyphone | optional; only if you want to remap instruments |

No source MIDI, generated `.s`, or intermediate mapping file is shipped with this walkthrough. The steps below describe exactly what to change locally. WL4Editor ships `MPlayCompat.s`; a third-party `MPlayDef.s` include is also accepted by the compiler and is not required in the repository.

The important path is **not**:

```text
MIDI -> Sound Manager Import
```

It is:

```text
MIDI -> mid2agb -> M4A .s -> adapt to WL4Editor .s -> Sound Manager Import All -> Save
```

---

## 2. Inspect the MIDI before converting

The sample MIDI has:

- format 1;
- PPQ 96;
- 17 `MTrk` chunks;
- only 6 tracks that actually contain notes;
- about 110 BPM;
- no `[` / `]` loop markers.

Two consequences:

1. WL4 song headers allow at most **16 tracks**. Empty tracks must be dropped or merged. `mid2agb` dropped them automatically and produced 6 tracks.
2. There is no loop metadata. For a BGM, use `mid2agb -F` so each track gets a `GOTO` back to its start.

The MIDI's instruments are General MIDI. WL4 bank 3 is not a General MIDI bank, so a naive conversion uses GM program numbers as M4A `VOICE` numbers and can select unused Programs. The important tracks were remapped to real bank-3 Programs:

| GM program | MIDI part | WL4 bank 3 Program |
|---|---|---|
| 11 | vibraphone | 15 `InstrumentVibraphone01C3` |
| 33 | acoustic bass | 2 `InstrumentBassEle01C3` |
| 82 | lead 2 sawtooth | 79 `InstrumentSynthSquare1C4` |
| 35 | fretless bass | 36 `InstrumentBassEle05C3` |
| 40 (channel 9) | drums | 127 `DrumKit127` |

The mapping is approximate but ensures every track selects a real, used Program. In bank 3, Program 123 is a voice/effect kit (Wario voice phrases), not a general drum kit; Program 127 is the better drum choice and contains the bass-drum/snare/handclap samples used by this MIDI's drum notes.

The complete MIDI-to-M4A track map is:

| MIDI `MTrk` | Content | Notes | M4A track |
|---|---|---:|---:|
| 1 | tempo/conductor | 0 | - |
| 2 | MIDI Ch. 1, GM 11 | 560 | 1 |
| 3 | MIDI Ch. 2, GM 33 | 112 | 2 |
| 4 | MIDI Ch. 3, GM 82 | 98 | 3 |
| 5 | MIDI Ch. 4, GM 35 | 112 | 4 |
| 6 | MIDI Ch. 5, GM 11 | 24 | 5 |
| 7–10 | empty MIDI channels | 0 | - |
| 11 | MIDI Drums, GM 40 | 504 | 6 |
| 12–17 | empty MIDI channels | 0 | - |

`mid2agb` drops the empty conductor/empty-channel tracks and keeps these six note-bearing tracks. The M4A header therefore has `NumTrks = 6`.

Polyphone is optional here, but it is the easiest way to inspect the exported bank before choosing replacements. Open `base/soundfont/WL4.sf2`; the exported file contains 405 samples, 939 instruments, and 939 presets. The preset list is where the `VG003P...` names from bank 3 are found. Sample names in the SoundFont are limited to 20 bytes, so a sample such as `InstrumentUkuleleG2` appears as `S0000 InstrumentUkul`; use the `S0000` id or the full name in the Sound Manager, not the shortened SoundFont string.

A MIDI notation editor (such as MuseScore, if your version supports the workflow) is useful for checking the notes and hearing a rough version of the exported MIDI. Open the `.mid` file as a score, or use it only as a notation preview; it does not compile into WL4 M4A data. If you want to use `WL4.sf2` as a sound source rather than a score, put it in that editor's SoundFonts folder, restart it, and select the SoundFont in its Mixer.

---

## 3. Build `mid2agb`

Build the `mid2agb`-compatible source with the Qt/MinGW toolchain you already have configured. The exact path is environment-specific; do not copy a path from another machine:

```bat
cd /d <path-to-mid2agb-source>
mingw32-make CXX=g++ clean
mingw32-make CXX=g++
```

Run the build from a shell where the compiler and its runtime DLLs are on `PATH`. The result is the compiler executable used below.

Compile the MIDI with the loop option:

```bat
mid2agb.exe sample.mid sample_F.s -F
```

The output has:

- `.include "MPlayDef.s"` (the WL4Editor compiler also accepts `.include "MPlayCompat.s"`);
- `.equ` song metadata;
- 6 track labels;
- a song header at the **end** of the file;
- a `GOTO` at the end of each track for looping.

`-F` is what gives us the desired “loop from start to end” behavior. Without it the song ends at `FINE`.

---

## 4. Export the Sound Manager project first

Open the test ROM in WL4Editor and choose:

```text
Managers -> Sound Manager
```

![Sound Manager tree](tutorials/images/sound-manager/01-sound-manager.png)

Press **Export All**. The default folder is next to the ROM:

```text
<rom folder>/<rom name>_sound/
```

![Export confirmation](tutorials/images/sound-manager/02-export.png)

The 672 source is:

```text
overrides/songs/0672.s
```

Keep the original file. We will replace it with the adapted MIDI source.

---

## 5. Adapt the `mid2agb` source

A raw `mid2agb` file cannot be dropped into the Sound Manager yet. The differences are:

1. `.include "MPlayDef.s"` / `MPlayCompat.s` must be resolvable;
2. the track data and header may be split across `.text` and `.rodata`;
3. the song header may be at the end; the compiler normalizes a structurally valid header to the start of `.text`;
4. labels/pointers must become GBA pointers;
5. the bank pointer is a placeholder filled by the Sound Manager.

The practical adapter does this:

```text
[mid2agb .s]
  -> keep or add .include "MPlayCompat.s"
  -> define voicegroup000 = 0
  -> keep the track data in .text and the header in .rodata if present
  -> the compiler normalizes a valid header to the start of .text
  -> save as overrides/songs/0672.s
```

Make the adaptation by hand in a plain text editor:

1. Open the generated `sample_F.s`.
2. Keep `.include "MPlayDef.s"`, or replace it with `.include "MPlayCompat.s"`. The WL4Editor compiler resolves either include.
3. Define `voicegroup000` as `0`.
4. Keep the track data in `.text`; keep `.section .rodata` for the header if present.
5. The header may remain at the end; the compiler moves a validated header block to the start of `.text`.
6. Keep `NumTrks`, priority and echo in the header. Do not add `@ wl4-*` metadata; song name, bank, `ms` and `me` are project fields in the Sound Manager and the project manifest.
7. Change the `VOICE` values as listed in the mapping table above.
8. Save the result as `overrides/songs/0672.s`.

The override index maps `id` 672 to `overrides/songs/0672.s`; the filename itself does not select the slot. Export All does not overwrite this override. `MPlayCompat.s` is the clean-room include shipped with the project.

Generated vanilla sources include descriptive `@ bar` comments. A MIDI-converted override does not get automatic bar comments; add them yourself or use the source only for notes.

The header block must start with:

```asm
sample_F:
.byte 6      @ NumTrks
.byte 0      @ NumBlks
.byte pri    @ Priority
.byte rev    @ Reverb
.word grp
.word track1
...
```

The bank pointer word is deliberately zero. The Sound Manager writes the bank pointer selected by the project when it saves the song.

### Why the GBA pointer detail matters

Track pointers in the assembled song are GBA pointers. The compiler links the `.s` at `dataAddress + 0x08000000` and copies the resulting bytes back to the ROM file offset.

If you see a song that is silent or immediately ends after a save, check the track pointer values in the song header. A pointer below `0x08000000` is suspicious.

---

## 6. Import and save

Replace the project's 672 source with the adapted file, then press **Import All**.

![Import staged](tutorials/images/sound-manager/03-import.png)

The dialog reports:

```text
1 song(s), 0 sample(s) and 0 program(s) staged for import.
```

The Sound Manager shows:

```text
Changed: 1
```

Before saving, open the song detail and set its project fields: Name, Bank id, Track group ms and Track group me. These are stored in the manifest and Song Table; they are not read from the `.s`.

![Changed song](tutorials/images/sound-manager/04-changed.png)

Press **Save**.

The first save may fail if the ARM EABI path is not configured:

![EABI error](tutorials/images/sound-manager/05-eabi-error.png)

Configure the `bin` folder in the Patch Manager, then return to the Sound Manager and press Save again. Sample/WAV/SF2/PSG-only saves do not need EABI, but song assembly does.

On success the dialog closes and the editor reloads the ROM. The Output dock reports the save counts after the reload:

![Output dock after Sound Manager save](tutorials/images/sound-manager/09-output-log.png)

### What the save changes

The Sound Manager writes a `SoundSongChunk` for song 672 and updates the Song Table entry.

It does not need to rebuild bank 3 because this test only changes the song's track data, not samples or Programs.

The new song header has:

- 6 tracks;
- bank pointer `0x080963E0` (GeneralMusic);
- track pointers in the `0x08xxxxxx` space;
- 6 backward `GOTO`s for the loop.

The assembled `.text` payload in this walkthrough is 1900 bytes. This number is only a sanity check for this particular arrangement; it is not a required song size.

---

## 7. Verify in the Sound Manager

Reopen the Sound Manager and search for `672`.

![Final song detail](tutorials/images/sound-manager/06-final.png)

The important fields are:

```text
ID: 672
State: Custom
Bank: GeneralMusic (3)
Tracks: 6
ROM address: 0x78F97C
```

The track addresses are in the new `SoundSongChunk`.

Now give the ROM to mGBA or BizHawk and enter the first door of Hall of Hieroglyph. The BGM should be the sample MIDI, looping from the beginning to the end.

---

## 8. What is still rough

This is a functional test, not a finished arrangement.

- The GM → bank-3 mapping above is approximate; the instruments are in the right families, not note-for-note identical to the source MIDI.
- `-F` loops the track, but there is no musical loop-point editor in this workflow.
- The adapter is a developer step; Sound Manager has no `Import MIDI` button.
- `mid2agb` emits its own `MPlayDef.s` macros. WL4Editor's compiler can replace that include with `MPlayCompat.s`; do not commit a Nintendo `MPlayDef.s` copy to HackVault or WL4Editor.
- The first save after a new sample rewrites all sample chunks; this test only changes a song, so that does not happen here.

Further refinement would audition `WL4.sf2` in Polyphone and adjust the `VOICE` values or layer additional bank-3 Programs. The table above is a starting point, not a general GM mapping.

---

## 9. The design issue this exposed

The Sound Manager is usable for this task, but not agent-friendly or beginner-friendly for MIDI replacement:

1. no MIDI import;
2. no “replace this song from a file” action;
3. external `mid2agb`/Sappy knowledge required;
4. `.s` header order and track-pointer rules are implicit;
5. 16-track limit is not surfaced before import;
6. loop handling is a compiler flag, not a UI choice;
7. no instrument-mapping UI.

A useful future change would be a **Sound Manager → Import MIDI** command that:

- invokes `mid2agb`;
- prunes/merges to 16 tracks;
- moves the header and applies the Sound Manager wrapper;
- lets the user choose a bank and a loop mode;
- maps GM programs to WL4 Programs;
- reports the resulting track count and loop targets before saving.

That is a real feature, not a small UI tweak. For now, the external bridge above is the working path.

---

## 10. Quick checklist

- [ ] Copy ROM and MIDI to a neutral test folder.
- [ ] Export All; keep the original 672 `.s`.
- [ ] Build `mid2agb`.
- [ ] `mid2agb input.mid output.s -F`.
- [ ] Adapt the `.s`: MPlayCompat/MPlayDef include, `.text`; the compiler normalizes a valid header; set name/bank/ms/me in the Sound Manager.
- [ ] Place the source at `overrides/songs/0672.s`.
- [ ] Import All; check `Changed`.
- [ ] Configure ARM EABI in Patch Manager.
- [ ] Save; reopen; confirm State `Custom` and Tracks 6.
- [ ] Test in mGBA/BizHawk.
- [ ] If the instruments are wrong, remap `VOICE` values.

---

Continue with [Part 5: Safe Re-export, Selected Actions, and MIDI to `.s`](tutorials.html#sound-manager-5.md) or go back to [Part 3](tutorials.html#sound-manager-3.md).
