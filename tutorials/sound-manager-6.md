# WL4 Sound Manager from Zero, Part 6: Project Internals and Save Format

This chapter is the reference for what the project folder actually contains and what Save writes back into the ROM. It complements the editing walkthroughs in Parts 1–5.

---

## 1. Project folder

The default project folder is next to the ROM:

```text
<rom directory>/<rom name>_sound/
    soundmanifest.json
    README.txt
    psg.json
    songs/
        0001_SoundWarioWalk.s
        0001_SoundWarioWalk.s.exported.s   (only on a later full export)
        0001_SoundWarioWalk.mid
        MPlayCompat.s
    samples/
        0000_InstrumentUkuleleG2.wav
    soundfont/
        WL4.sf2
```

All addresses stored in the exported data are **ROM file offsets**. The GBA `0x08000000` base is added only when a pointer is written back into the ROM.

The `.s` files are the authoritative song source. MIDI is a lossy convenience export.

---

## 2. Song source and import

Each `.s` contains:

- metadata comments (`@ wl4-name`, `@ wl4-bank`, `@ wl4-ms`, `@ wl4-me`, `@ wl4-priority`, `@ wl4-echo`, ...);
- the song header;
- one track stream per track;
- labels for `GOTO`/`PATT`/`REPT` targets;
- symbolic command rows for known commands;
- raw `.byte` fallback for unknown commands and omitted/running-status runs;
- `.include "MPlayCompat.s"`.

`Import All` hashes each `.s` against the manifest. Only changed files are staged. On Save, only songs with `changed == true` and `importFromS == true` are assembled. The compiled payload is written as a `SoundSongChunk`, and the Song Table entry is patched directly.

There is no sound-list chunk: WL4 already has direct song-table pointers.

### 2.1 The metadata block

A typical exported song starts with:

```asm
@ wl4-song: 1
@ wl4-name: SoundWarioWalk
@ wl4-bank: 1
@ wl4-player: 6
@ wl4-ms: 6
@ wl4-me: 6
@ wl4-priority: 10
@ wl4-echo: 0
```

These comments are not all equivalent. Some are used by the importer, some are only display/model data, and one is ignored.

| Field | What it means | Does it change the ROM on Save? |
|---|---|---|
| `@ wl4-song` | Human-readable song id. The importer does not use it. | No |
| `@ wl4-name` | Display name stored in the in-memory song model. | No; names are not part of the song chunk |
| `@ wl4-bank` | Bank id selected by this song. | Yes, via the bank pointer written into the header |
| `@ wl4-player` | Legacy fallback for `wl4-ms`; not a separate player-table id. | Only if `@ wl4-ms` is missing |
| `@ wl4-ms` | First 16-bit word written to the Song Table entry. | Yes |
| `@ wl4-me` | Second 16-bit word written to the Song Table entry. | Yes |
| `@ wl4-priority` | Priority shown by the model/UI. | The compiled **header byte** controls the binary; see below |
| `@ wl4-echo` | Echo value shown by the model/UI. | The compiled **header byte** controls the binary; see below |

### 2.2 Which file identifies the target slot?

The manifest, not `@ wl4-song`, identifies the target:

```json
{
  "songs": [
    {
      "id": 1,
      "sFile": "songs/0001_SoundWarioWalk.s",
      "sHash": "...",
      "name": "SoundWarioWalk",
      "bankId": 1,
      "ms": 6,
      "me": 6,
      "priority": 10,
      "echo": 0
    }
  ]
}
```

`SoundImporter` reads `songs[].id` and uses it to find the ROM slot, then opens the path in `songs[].sFile`. It does **not** read `@ wl4-song`, and it does not infer the slot from the filename alone.

Therefore:

- changing `@ wl4-song` alone does **nothing**;
- renaming `0001_SoundWarioWalk.s` without changing `sFile` makes the import report a missing file;
- the filename is only meaningful because `soundmanifest.json` points at it;
- `Export Selected` also uses the manifest entry and its `sFile`.

If you really need to reassign a source to a different slot, you must change the manifest `id`/`sFile` pair deliberately. That replaces the target slot and is not a normal editing operation; keep a backup. There is no slot-reassignment UI.

### 2.3 Name, bank, ms/me and the JSON

For normal editing, edit the `.s`; do not hand-edit the JSON values.

- `@ wl4-name`: changing it changes the model display name. The manifest `name` is generated display/index metadata; the importer does not read it to set the model name. The ROM itself does not store the name. The existing filename does not change automatically.
- `@ wl4-bank`: the source value wins over the manifest `bankId`. The bank must exist and be a valid WL4 bank. The bank pointer in the header is a placeholder; Save writes the real pointer. Do not fill it by hand.
- `@ wl4-ms` and `@ wl4-me`: the source values win over the manifest `ms`/`me`. The importer clamps them to 0..7 and Save writes them into the Song Table entry.
- `@ wl4-player`: this is only a fallback for `wl4-ms`. Because a normal export also writes `@ wl4-ms`, editing only `@ wl4-player` normally has no effect.
- `@ wl4-priority` and `@ wl4-echo`: these are parsed into the model, but Save compiles the `.s` header bytes as written. Changing only the comment does not change the compiled priority/echo; change both the comment and the header row.

The header row is the first `.byte` row:

```asm
.byte 6, 0, 10, 0
@     ^  ^  ^   ^
@     |  |  |   +-- echo
@     |  |  +------ priority
@     |  +--------- unknown / block byte
@     +------------ NumTrks
```

Keep `@ wl4-priority` / `@ wl4-echo` and the corresponding header bytes consistent. If they disagree, the header controls the compiled song and the metadata controls the model/export display.

### 2.4 Other things the JSON does not replace

- Track count comes from the header `NumTrks` and its track pointer list, not from a JSON field or an `@ wl4-*` comment.
- Adding/removing a track requires editing the header and track pointers. If the source explicitly declares `NumTrks` outside 1..16 in a comment, the importer rejects it; Save also validates the compiled binary.
- `@ wl4-song` is metadata only; it cannot move a song to another slot.
- The manifest `sHash` is a change detector. Do not hand-edit it to force or suppress an import; let Import All/Export All manage it.
- `.mid` files are export-only.

---

## 3. Samples

Samples are exported twice:

- as editable 16-bit mono WAV files;
- inside the SoundFont 2 file.

`Import All` accepts changed WAVs and/or changed SF2 sample data. Each saved sample chunk has the tail:

```text
W4S2 + sample id + sample name
```

This lets ids and names survive a parser reload. New SF2 sample entries become new sample slots. The first save after adding one rewrites all sample chunks with those trailers to keep ids stable.

WAV is the direct PCM edit. WAV wins if both the WAV and SF2 change the same sample.

---

## 4. PSG sidecar

`psg.json` stores raw 12-byte PSG Program/sub-voice records:

```json
{
  "format": "WL4Editor.psg",
  "version": 1,
  "programs": [
    {
      "kind": "program",
      "bank": 1,
      "program": 0,
      "raw": "013c007f0200000000000f00"
    }
  ]
}
```

Edit `raw` in place to change pan/ADSR/type bytes. The importer compares it against the manifest hash; changed records mark their Program and rebuild the containing bank.

`raw[4..7]` is preserved/rebuilt as the PSG wave pointer for wave voices.

SF2 cannot represent PSG; keep those edits in `psg.json`.

---

## 5. SoundFont

The SF2 writer creates:

- one preset per sampled/key-split/drum Program;
- one instrument per Program;
- sample references, key ranges, loops, pan and ADSR;
- no PSG Programs, because SF2 cannot represent them.

The importer handles:

- sample PCM/loop replacement;
- simple-Program sample assignment, pan and ADSR;
- key-split/drum sample/pan/ADSR updates for layout-compatible zones;
- new sample slots.

SF2 presets whose bank/program index lands on an unused GBA program slot are created there as simple sample Programs. Presets outside the bank data or on already-used non-simple slots are skipped. ADSR conversion is approximate.

---

## 6. Save format

Sound data is saved through `ROMUtils::SaveFile`, not through `SaveLevel`.

| Chunk | Id | Trailer / purpose |
|---|---|---|
| `SoundBankChunk` | `0x17` | `W4BK + bank id`; rebuilt bank data |
| `SoundSongChunk` | `0x18` | assembled song header + tracks |
| `SoundSampleChunk` | `0x19` | sample header/PCM + `W4S2` id/name trailer |

Bank chunks are rebuilt when a Program or one of its samples changes. Internal bank pointers are rebased, sample pointers are rewritten, and all Song headers using that bank are patched. Old chunks are invalidated.

Banks not used by any non-empty Song are not rewritten.

---

## 7. Script API

The Script dock exposes:

```javascript
var folder = Sound.ExportSoundProject();            // default folder
var report = Sound.ImportSoundProject("", true);    // stage + save + reload
```

`ImportSoundProject(folder, false)` stages only.

`ExportSoundProject(folder)` accepts an explicit folder.

---

## 8. Practical consequences

- A song edit does not require touching samples or the SF2.
- A sample edit does not require touching songs; the same `VOICE` still selects the same Program, but its sample pointer is rebuilt.
- An instrument key-range/ADSR/pan edit belongs in the SF2.
- A PSG edit belongs in `psg.json`.
- `soundmanifest.json` is generated index data; do not hand-edit hashes, addresses or ids unless you are deliberately repairing the manifest.
- `@ wl4-*` metadata is read by the importer, not decoration.
- Export All preserves an existing `.s`; fresh output is `.exported.s`.
- Import All only assembles changed songs, and only on Save.

---

## 9. Limits

- New SF2 presets are created only in unused, in-range GBA program slots.
- Key-split layouts needing more sub-voice slots than the bank holds are skipped with a warning.
- PSG Programs are preserved in Bank chunks but are not editable through SF2.
- ADSR mapping is approximate.
- `.mid` is export-only.
- New banks are not created.
- SFZ is not implemented.
- The first save after adding a sample rewrites all sample chunks to establish stable ids.

---

Continue with [Part 7: MPlay Compiler Reference](tutorials.html#sound-manager-7.md) or go back to [Part 5](tutorials.html#sound-manager-5.md).
