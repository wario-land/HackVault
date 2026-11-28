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
        0001.s
        0001.s.exported.s   (only on a later full export)
        0001.mid
        MPlayCompat.s
    samples/
        0000_InstrumentUkuleleG2.wav
    soundfont/
        WL4.sf2
```

All addresses stored in the exported data are **ROM file offsets**. The GBA `0x08000000` base is added only when a pointer is written back into the ROM.

The `.s` files are the authoritative song source. MIDI is a lossy convenience export.

---

## 2. Song source and project metadata

A song source contains only song-chunk data:

- `.include "MPlayCompat.s"`;
- the song header;
- one track stream per track;
- labels for `GOTO`/`PATT`/`REPT` targets;
- symbolic command rows for known commands;
- raw `.byte` fallback for unknown commands and omitted/running-status runs.

```asm
@ WL4Editor MPlay source
@ Song metadata lives in soundmanifest.json and the Sound Manager.
.include "MPlayCompat.s"

.text
.align 2
Song0001:
.byte 1, 0, 10, 0   @ NumTrks, unknown, priority, echo
.byte 0, 0, 0, 0   @ Bank pointer placeholder
.word Song0001_Track00
```

There are no `@ wl4-*` comments in the source. The project owns all song-level metadata:

```json
{
  "id": 1,
  "name": "SoundWarioWalk",
  "bankId": 1,
  "ms": 6,
  "me": 6,
  "priority": 10,
  "echo": 0,
  "sFile": "songs/0001.s",
  "mFile": "songs/0001.mid"
}
```

The fields have distinct owners:

| Data | Stored in | Edited in |
|---|---|---|
| song id / target slot | manifest `id` + `sFile` | project/manifest; not by filename or a comment |
| display name | manifest | Sound Manager Name field; manifest is updated on Save |
| bank id | manifest | Sound Manager Bank id field |
| `ms` Trackgroup1 | manifest + Song Table entry | Sound Manager Track group ms field |
| `me` Trackgroup2 | manifest + Song Table entry | Sound Manager Track group me field |
| `priority` | `.s` header byte 2 | `.s` header byte |
| `echo` | `.s` header byte 3 | `.s` header byte |
| track count | `.s` header byte 0 + pointer list | `.s` header/pointers |

`ms` is the MPlay track-group/player slot (`mplay_table[ms]`). `me` is preserved as `MusicInfo.Trackgroup2`; the vanilla engine has no reader for it, but the field remains editable for custom uses.

`priority` is the song start/replace priority. `echo` is the sound-mode/reverb byte; bit 7 enables the SoundMode call and the low 7 bits supply the level. Both are compiled from the header bytes.

The Song editor displays **Editable: project source found** when the manifest and `.s` source exist; otherwise it displays **Editing requires Export All** and disables the project fields.

The filenames are ID-only:

```text
songs/0001.s
songs/0001.mid
songs/MPlayCompat.s
```

`Import All` walks `soundmanifest.json`, uses `id`/`sFile`, and applies name/bank/`ms`/`me` from the manifest. A changed source or changed project metadata stages that song. On Save, only changed songs are compiled.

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
- Song name, bank, `ms` and `me` are project metadata; they are edited in the Sound Manager, not in `.s` comments.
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
