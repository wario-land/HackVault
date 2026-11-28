# WL4 Sound Manager from Zero, Part 5: Safe Re-export, Selected Actions, and MIDI to `.s`

This chapter covers the workflows added after the first four parts:

- the symbolic `.s` format and `MPlayCompat.s`;
- what **Export All** does when a project already exists;
- how **Export Selected** behaves when there is no complete project yet;
- how to bring a MIDI-converted or hand-written `.s` into the project;
- why **Import All** does not compile every song;
- which limitations remain.

The short version:

> `overrides/` is the authoritative user layer; `base/` is a generated vanilla baseline. A full export rebuilds base and never overwrites overrides. MIDI still needs an external MIDI-to-M4A step; there is no built-in MIDI importer yet.

---

## 1. Source format at a glance

Export writes a symbolic `.s`:

```asm
.include "MPlayCompat.s"

.byte VOICE, 0   @ raw: 0XBD, 0X00
.byte N01, 0X3C, 0X64   @ raw: 0XD0, 0X3C, 0X64
.byte W03       @ raw: 0X83
```

`MPlayCompat.s` is copied to `base/songs/MPlayCompat.s`; it is WL4Editor's clean-room constants file, not Nintendo's `MPlayDef.s`. The compiler resolves either include name.

Running-status notes/commands are decoded into explicit rows with a comment such as:

```asm
.byte N01, 0X37, 0X34   @ running status: opcode omitted; raw args: 0X37, 0X34
```

Only genuinely unknown or ambiguous bytes use a raw fallback row.

That keeps the source reconstructible even where the disassembler is not fully semantic. `PATT`, `PEND`, `REPT` and `MEMACC` are preserved when written explicitly; the exporter never invents them. For the full instruction table, note-duration gaps and aliases, see [Part 7](tutorials.html#sound-manager-7.md).

## 2. Export All rebuilds Base and preserves Overrides

The generated baseline lives under `base/`. Export All can delete and rebuild it:

```text
base/
  soundmanifest.json
  songs/
  samples/
  soundfont/WL4.sf2
  psg.json
```

The user layer lives under `overrides/`:

```text
overrides/
  overrides.json
  songs/<id>.s
  samples/<id>.wav
  soundfont/WL4.sf2
  psg.json
```

Rules:

- `base/` is disposable; Export All rebuilds it.
- `overrides/` is never deleted or overwritten by Export All.
- Effective source is `overrides/` first, then `base/`.
- Existing overrides are preserved even if the ROM changes.
- If the opened ROM contains modified songs/samples without source files, Export All compares them with the hardcoded vanilla baseline and writes differences into `overrides/`.

There is no `.exported.s` file.

### Creating an override

Copy the generated `base/songs/<id>.s` to `overrides/songs/<id>.s`, then edit the override. For a sample, put the replacement WAV at `overrides/samples/<id>.wav`. SF2 and PSG are whole-file overrides.

For a quick experiment, `base/` itself is editable, but the next Export All replaces it. Use `overrides/` for work you want to keep.

### Vanilla bar comments

Generated vanilla `.s` files include bar comments from the hardcoded vanilla table, for example:

```asm
@ bar 1 (4/4)
.byte ...
@ bar 2 (3/4)
.byte ...
```

These are comments, not labels. They describe the vanilla bar layout and do not change the assembled bytes. They are only emitted for `Vanilla` songs; override sources and user MIDI conversions do not get automatic bar comments.

### First export

The first Export All creates the complete base tree and an empty override index. Later exports rebuild base and keep overrides.

---

## 3. Export Selected without a prior full export

**Export Selected** needs a manifest to merge one entry into. If there is no `base/soundmanifest.json`, it runs **Export All** first, with a confirmation message. The selected item is included in that full export, so the selected action is complete.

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
  -> place in <rom>_sound/overrides/songs/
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

1. Keep the track data in `.text`; keep `.rodata` if the source uses it for the header.
2. Leave a structurally valid header anywhere; the compiler normalizes it to the start of `.text`.
3. Keep `.include "MPlayDef.s"` or replace it with `.include "MPlayCompat.s"`. The WL4Editor compiler resolves either one.
4. Keep the bank pointer word as zero; the Sound Manager fills it.
5. Do not add `@ wl4-*` metadata. Set name, bank, `ms` and `me` in the Sound Manager after Import All.
6. Check that `NumTrks` is 1..16.
7. Map General MIDI Programs to real WL4 bank Programs; do not copy a GM program number blindly into `VOICE`.
8. Save it as `overrides/songs/<id>.s`. The override wins over the generated base source.

The exported `base/songs/MPlayCompat.s` is available for standalone EABI assembly.

### 5.3 Header normalization

WL4Editor expects the song header at offset 0 of the chunk. The compiler recognizes a structurally valid header block, including one placed at the end or in `.section .rodata`, and moves it to the start of `.text` before assembly.

Header detection is strict: it validates the four header bytes, the bank-word form, and the track-pointer labels. If there are multiple candidates, no candidate, numeric track pointers, or an out-of-range track count, compilation fails instead of guessing.

For vanilla projects Export All already writes the header first. For an external `.s`, keep the header structurally valid and let the compiler normalize it.

### 5.4 Safety rules

- Keep the generated base source as a reference; Export All preserves user overrides.
- Keep a clean ROM and a copy of the project folder.
- Import All and read the changed counts before Save.
- Test one song first.
- Do not use a `.mid` as an import source; it is export-only.
- Do not assume all GM instruments exist in the WL4 bank.

### 5.5 Restoring a vanilla song

If a song is a custom chunk and no override exists, Import All stages a vanilla restore.

1. Make sure `overrides/songs/<id>.s` does not exist.
2. Press **Import All**.
3. The tree shows `Restore` and the Song panel shows `Restore vanilla (staged)`.
4. The ROM address and track addresses come from the hardcoded vanilla base manifest.
5. Press **Save**.

Import All only stages. Save invalidates the current custom song chunk and writes the original Song Table entry. This path does not compile and does not require ARM EABI.

The restore is valid for case A only: the original vanilla bytes must still exist in the ROM. A song whose original bytes were overwritten in place cannot be restored from the entry pointer.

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
- Header normalization is structural and refuses ambiguous layouts.
- No automatic `PATT`/`REPT` generation.
- Running-status notes/commands are decoded; only unknown or ambiguous bytes remain raw fallback.
- Only Song and Sample have selected export/import.
- Sample entry restoration is not implemented; samples use base/override files.
- Export All rebuilds `base/` and never overwrites `overrides/`.
- A full export still regenerates samples, SF2, PSG, MIDI and manifest files.
- Song changes are compiled only on Save, and only for changed songs.

---

## 8. Quick checklist

For a hand-edited or MIDI-converted song:

- [ ] Copy the ROM and project folder.
- [ ] Export All once.
- [ ] Keep the generated `base/songs/<id>.s` as a reference.
- [ ] Convert MIDI to `.s` with `mid2agb`/`midi2agb`.
- [ ] Keep a valid header structure and `.text`; the compiler normalizes a header at the end; keep the `MPlayCompat.s` include.
- [ ] Set name, bank, `ms` and `me` in the Sound Manager.
- [ ] Map `VOICE` values to real bank Programs.
- [ ] Put the file at `overrides/songs/<id>.s`.
- [ ] Import All; confirm only the intended song is changed.
- [ ] Save; listen in mGBA/BizHawk.
- [ ] Re-export only when you want a fresh base; overrides are not overwritten.

---

Continue with [Part 6: Project Internals and Save Format](tutorials.html#sound-manager-6.md) or go back to [Part 4](tutorials.html#sound-manager-4.md).
