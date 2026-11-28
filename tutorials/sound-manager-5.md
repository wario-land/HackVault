# WL4 Sound Manager from Zero, Part 5: Safe Re-export, Selected Actions, and MIDI to `.s`

This chapter covers the workflows added after the first four parts:

- the symbolic `.s` format and `MPlayCompat.s`;
- what **Export All** does when a project already exists;
- how **Export Selected** behaves when there is no complete project yet;
- how to bring a MIDI-converted or hand-written `.s` into the project;
- why **Import All** does not compile every song;
- which limitations remain.

The short version:

> `.s` is the authoritative source. A full export must never silently overwrite a source you edited. MIDI still needs an external MIDI-to-M4A step; there is no built-in MIDI importer yet.

---

## 1. Source format at a glance

Export writes a symbolic `.s`:

```asm
.include "MPlayCompat.s"

.byte VOICE, 0   @ raw: 0XBD, 0X00
.byte N01, 0X3C, 0X64   @ raw: 0XD0, 0X3C, 0X64
.byte W03       @ raw: 0X83
```

`MPlayCompat.s` is copied to `songs/MPlayCompat.s`; it is WL4Editor's clean-room constants file, not Nintendo's `MPlayDef.s`. The compiler resolves either include name.

Unknown commands and omitted/running-status argument runs remain raw `.byte` rows with a comment such as:

```asm
@ raw fallback (unknown command or omitted/running-status form)
```

That keeps the source reconstructible even where the disassembler is not fully semantic. `PATT`, `PEND`, `REPT` and `MEMACC` are preserved when written explicitly; the exporter never invents them. For the full instruction table, note-duration gaps and aliases, see [Part 7](tutorials.html#sound-manager-7.md).

## 2. Full export preserves your `.s`

This is the most important safety rule.

When **Export All** runs and the target already contains:

```text
songs/0001.s
```

WL4Editor does **not** overwrite that file. It writes the fresh disassembly as:

```text
songs/0001.s.exported.s
```

The existing `.s` remains the project's authoritative source. This protects:

- hand-edited `.s` files;
- MIDI-converted `.s` files;
- files copied from another project;
- changes you made but have not imported yet.

### What to do with `.exported.s`

- If your `.s` is still good, ignore `.exported.s`.
- If you want the fresh disassembly, compare the two files and copy only the regions you need.
- If you intentionally want to discard your edits, delete or rename the old `.s`, then run Export All again. With no target `.s`, the generated file is moved into the normal name.
- `.exported.s` is not listed in `soundmanifest.json`; Import All ignores it.

### First export

If the target `.s` does not exist, the fresh file is moved into the normal name and the manifest records its hash. That is the normal first-export case.

### What still gets regenerated

The export still refreshes:

- `soundmanifest.json`;
- `.mid` files;
- `samples/*.wav`;
- `soundfont/WL4.sf2`;
- `psg.json`;
- `README.txt`;
- `songs/MPlayCompat.s`.

Only existing `.s` files are protected.

---

## 3. Export Selected without a prior full export

**Export Selected** needs a manifest to merge one entry into. If there is no `soundmanifest.json`, it runs **Export All** first, with a confirmation message. The selected item is included in that full export, so the selected action is complete.

Workflow:

```text
Select Song or Sample
  -> Export Selected
  -> no manifest?
       -> Export All runs
       -> selected item is already present
  -> manifest exists?
       -> export selected .s/.mid or .wav
       -> update one manifest entry
```

Export Selected still only supports **Song** and **Sample**. Bank, Program and Player rows cannot be exported this way.

---

## 4. Import All: only changed sources are compiled

Import All does not compile anything. It stages changes in memory.

When you press **Save**, `SoundSave` builds jobs only for songs where:

```text
song.changed == true
song.importFromS == true
```

Unchanged vanilla songs never enter the compiler. This is why a full project with hundreds of unchanged `.s` files does not freeze the UI on Save.

Measured on the current test set:

- no changes: `changed songs=0`, no song compilation;
- one edited `.s`: `changed songs=1`, approximately 2 seconds including Save;
- all 659 exported symbolic sources can be compiled individually (`659/659` in the current test).

If every song is changed, every changed song is compiled. That is expected. The protection is against compiling unchanged files, not against a genuinely full rewrite.

---

## 5. Bringing in a MIDI-converted `.s`

There is still **no MIDI import button**. A MIDI must be converted to M4A track data first.

Recommended shape of the workflow:

```text
MuseScore / DAW
  -> export MIDI
  -> mid2agb / midi2agb
  -> M4A .s
  -> adapt to WL4Editor .s
  -> place in <rom>_sound/songs/
  -> Sound Manager -> Import All
  -> Save
```

### 5.1 Convert MIDI

Use a `mid2agb`-compatible converter. `midi2agb` is generally the better starting point because it supports loop markers and bar-level `PATT` compression. A classic `mid2agb -F` loop is also usable.

The output normally has:

- `.include "MPlayDef.s"`;
- track labels;
- a song header at the **end**;
- possibly `.section .rodata`.

### 5.2 Make it a WL4Editor source

1. Change `.section .rodata` to `.section .text`.
2. Move the song header to the start of `.text`.
3. Keep `.include "MPlayDef.s"` or replace it with `.include "MPlayCompat.s"`. The WL4Editor compiler resolves either one.
4. Keep the bank pointer word as zero; the Sound Manager fills it.
5. Do not add `@ wl4-*` metadata. Set name, bank, `ms` and `me` in the Sound Manager after Import All.
6. Check that `NumTrks` is 1..16.
7. Map General MIDI Programs to real WL4 bank Programs; do not copy a GM program number blindly into `VOICE`.
8. Save it as `songs/<id>.s`; the manifest `sFile` path selects that source.

The exported `songs/MPlayCompat.s` is available for standalone EABI assembly.

### 5.3 Header-at-end is not automatically reordered

WL4Editor expects the song header at offset 0 of the chunk. The current compiler does not move a header from the end of a raw `mid2agb` output.

The reason is not just running-status decoding. Moving the header changes the layout of every track; all `GOTO`, `PATT` and `REPT` pointers must be recomputed against the new offsets. A byte-level copy without a complete label/control-flow model can produce a file that assembles but plays incorrectly.

For vanilla projects this is not a problem: Export All always writes the header first. For an external `.s`, move the header manually as described above.

### 5.4 Safety rules

- Keep the original `.s`; Export All will preserve it.
- Keep a clean ROM and a copy of the project folder.
- Import All and read the changed counts before Save.
- Test one song first.
- Do not use a `.mid` as an import source; it is export-only.
- Do not assume all GM instruments exist in the WL4 bank.

---

## 6. Cancel and unsaved edits

The dialog's Cancel path discards staged changes by reloading the model from the ROM. This covers:

- staged `.s` imports;
- staged WAV/SF2 sample imports;
- Sample parameter edits;
- Program key/pan/ADSR edits.

Export Selected and Export All do not write the ROM. Only Save does.

---

## 7. Current limits

- No built-in MIDI import.
- No automatic header-at-end normalization.
- No automatic `PATT`/`REPT` generation.
- Running-status argument runs remain raw fallback.
- Only Song and Sample have selected export/import.
- The first export of a project creates `.s` files; subsequent full exports preserve them and write `.exported.s`.
- A full export still regenerates samples, SF2, PSG, MIDI and manifest files.
- Song changes are compiled only on Save, and only for changed songs.

---

## 8. Quick checklist

For a hand-edited or MIDI-converted song:

- [ ] Copy the ROM and project folder.
- [ ] Export All once.
- [ ] Keep the original `<id>_*.s`.
- [ ] Convert MIDI to `.s` with `mid2agb`/`midi2agb`.
- [ ] Move header first; use `.text`; keep a valid `MPlayCompat.s` include.
- [ ] Set name, bank, `ms` and `me` in the Sound Manager.
- [ ] Map `VOICE` values to real bank Programs.
- [ ] Put the file at the manifest `sFile` path, normally `songs/<id>.s`.
- [ ] Import All; confirm only the intended song is changed.
- [ ] Save; listen in mGBA/BizHawk.
- [ ] If a later Export All writes `.exported.s`, compare instead of assuming
      the old source was overwritten.

---

Continue with [Part 6: Project Internals and Save Format](tutorials.html#sound-manager-6.md) or go back to [Part 4](tutorials.html#sound-manager-4.md).
