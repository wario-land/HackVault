# WL4 Sound Manager from Zero, Part 3: Import, Save, Recipes and Troubleshooting

---

This is the chapter you will come back to while actually editing.

It covers:

+ what Import All really does;
+ what Save really writes;
+ complete recipes for common changes;
+ the failure modes that look like "the editor is broken" but are usually a format mismatch;
+ the current limits of the Sound Manager.

The two rules from Parts 1 and 2 apply:

> `.s` is the source of truth; `.mid` is a preview.

> The UI stages changes; Save writes the ROM.

---

## 1. What Import All does

`Import All` does not blindly read every file. It walks the manifest and applies changes in a fixed order.

### 1.1 The manifest and override index

The generated base manifest stores the vanilla baseline:

```json
{
  "id": 1,
  "name": "SoundWarioWalk",
  "bankId": 1,
  "ms": 6,
  "me": 6,
  "sFile": "base/songs/0001.s",
  "sHash": "...",
  "mFile": "base/songs/0001.mid"
}
```

`overrides/overrides.json` stores active user overrides and their hashes. Import All resolves:

```text
overrides/songs/0001.s  if present
base/songs/0001.s       otherwise
```

The same override-first rule applies to samples, SF2 and PSG. The import does not use the `.mid` file as an input.

### 1.2 The import order

Import All stages:

1. changed override songs;
2. edited base songs;
3. vanilla restores for custom songs that have no override and a clean base;
4. changed WAV samples;
5. changed SF2 samples, Programs and banks;
6. changed PSG records.

After Import All, the selected Song panel is refreshed. A staged import shows `Imported (staged)` and pending ROM/track addresses. A staged restore shows `Restore vanilla (staged)`, the original ROM address, and the original track addresses. The tree status is `Changed` or `Restore`.

Import All does not write the ROM. Press **Save** to apply a staged restore.

### 1.3 WAV vs SF2

If the same sample is changed by both a WAV and the SF2, **WAV wins**. The SF2 change is ignored with a warning.

This is intentional. WAV is the direct PCM edit. SF2 is allowed to carry the same sample for preview/editing, but the explicit WAV is treated as more authoritative.

### 1.4 ROM hash warnings

The manifest stores the SHA-1 of the ROM used for export. If the current ROM has a different hash, the importer warns but continues, assuming the fixed sound-table layout is unchanged.

That warning is common after:

+ a previous save;
+ a patch applied outside WL4Editor;
+ a different regional ROM;
+ a ROM header edit.

Do not ignore it blindly. If the ROM is a different game/region, the fixed offsets may not be valid.

### 1.5 No changes

`No changes` usually means one of these:

+ you edited a `.mid`, not the effective `overrides/songs/*.s` or `base/songs/*.s`;
+ you edited a file but the importer is looking at a different project folder;
+ the `.s` file did not actually change;
+ the WAV/PSG/SF2 hash matches the manifest;
+ the PSG record is in a bank no non-empty song uses;
+ the SF2 preset targeted an already-used or out-of-range Program and was skipped.

See the troubleshooting table later.

---

## 2. What Save does

Save is a chunk-writing operation, not a simple file replacement.

### 2.1 The save graph

For a sample or Program change:

```text
sample chunk(s)
    -> affected bank chunk(s)
        -> Song headers that select those banks
            -> Song Table
```

For a song change:

```text
new SoundSongChunk
    -> Song Table pointer
    -> bank pointer inside the new song header
```

For a PSG change:

```text
PSG Program/sub-voice raw bytes
    -> containing bank chunk
        -> Song headers
```

### 2.2 The chunk types

| Chunk | Type | Trailer | Meaning |
|---|---|---|---|
| `SoundBankChunk` | `0x17` | `W4BK` + bank id | A rebuilt bank |
| `SoundSongChunk` | `0x18` | none | A rebuilt song header/tracks |
| `SoundSampleChunk` | `0x19` | `W4S2` + id + name | A sample header/PCM/name |

There is no `SoundListChunk`. The Song Table points directly at the song header, so WL4Editor updates that table entry.

### 2.3 Why banks are rebuilt

A bank is not a flat array. It contains pointers:

+ Program sample pointers;
+ key-split sub-voice base and key-table pointers;
+ drum sub-voice arrays;
+ PSG wave pointers.

If a sample or Program changes, the bank may need:

+ new sample pointers;
+ rebased internal pointers;
+ new key tables;
+ patched PSG raw bytes;
+ a new bank trailer.

The writer copies the old bank data, appends a `W4BK` trailer, and patches a fresh chunk. It does not assume the old bank is safe to edit in place.

### 2.4 Why songs move

A changed `.s` is assembled at the address where the new `SoundSongChunk` will live. The assembler needs the final address because the track bytes may contain absolute pointers.

After assembly, WL4Editor validates the track pointers and patches:

+ the Song Table entry;
+ the song header's bank pointer;
+ `ms`/`me`.

Songs that did not change but use a rebuilt bank get their **header bank pointer** patched in place. Their track data stays where it is.

### 2.5 Old chunks

Old chunks are invalidated. The chunk health scan runs after post-processing, so newly created bank chunks are not mistaken for orphans just because the Song Table has not been patched yet.

If a bank is not used by any non-empty song, the writer skips rebuilding it. A changed Program in an unused bank therefore does not produce a new bank chunk.

### 2.6 New samples and stable ids

When a new sample is added, the first save rewrites **all** sample chunks with `W4S2` trailers:

+ sample id;
+ sample name.

This is what makes ids stable across parser reloads. It is also why the first save after adding a sample can take noticeably longer and produce many chunks.

The alternative would be to renumber samples by first-reference order, which would break SF2 `Sxxxx` mappings and any edited sample names.

### 2.7 After Save

The dialog closes and WL4Editor reloads the ROM model. The project folder is **not** automatically re-exported. If you need fresh `.mid`, WAV, SF2, or base `psg.json`, run **Export All** again after saving.

---

## 3. Recipes

### Recipe A: change notes in an existing song

Use this for a melody, chord, or rhythm change.

1. Export the project.
2. Back up the ROM and the `_sound` folder.
3. Open the song's `.s`.
4. Change the note/key/duration bytes.
5. Keep all labels and the bank pointer placeholder.
6. Import All.
7. Verify `changed songs: 1`.
8. Save.
9. Listen in an emulator.
10. If it is wrong, restore the backup and repeat with a smaller change.

Do not edit the `.mid` and expect it to be imported.

### Recipe B: change an instrument's sample

1. Export.
2. Copy the generated WAV to `overrides/samples/<id>.wav` and edit the override.
3. Edit the PCM in Audacity or another editor.
4. Export as 16-bit mono WAV.
5. Import All.
6. Check `changed samples` and `changed banks`.
7. Save.

If the sample is shared, more than one bank may rebuild. That is normal.

### Recipe C: add a new sample

1. Open `WL4.sf2` in Polyphone.
2. Add the sample with a name matching `S####` (the writer's naming convention).
3. Assign it to an instrument/preset zone.
4. Save the SF2.
5. Import All.
6. Check `changed samples` and `changed programs`.
7. Save.

The first save writes all sample chunks with id/name trailers. This is expected. If the sample is not referenced by any Program, it may still become a chunk but no bank will use it.

### Recipe D: change pan or ADSR

Choose the correct level:

+ one track: edit `PAN`/`VOL` in `.s`;
+ one instrument: edit the Program/voice pan or SF2 zone pan;
+ one sample: edit the sample/SF2 sample pan;
+ one PSG Program: edit `overrides/psg.json`.

For SF2 ADSR:

1. open the preset in Polyphone;
2. change one of attack/decay/sustain/release;
3. save the SF2;
4. Import All;
5. Save;
6. listen.

ADSR is approximate. If the importer reports no change, the value may round back to the same 8-bit GBA value.

### Recipe E: change a PSG sound

1. Export.
2. Open `overrides/psg.json`.
3. Find the `bank`/`program` (and `sub` for a key-split/drum sub-voice).
4. Edit byte 3 for pan, or bytes 8..11 for ADSR.
5. Do not edit bytes 4..7 unless you know the wave pointer.
6. Save the JSON.
7. Import All.
8. Save.

PSG is not in the SF2. If you edit the SF2 and expect a PSG Program to change, it will not.

### Recipe F: add a new preset

1. Export.
2. Find a bank with an unused Program slot (use **Show Empty**).
3. In Polyphone, create a preset whose bank/program match that slot.
4. Keep the `VG...` name.
5. Save the SF2.
6. Import All.
7. Check that the Program is marked as changed/used.
8. Save.

The new preset becomes a simple sample Program. It does not create a new bank and does not create key-split/drum sub-voices.

### Recipe G: fix a loop

1. Determine whether the loop is a **song loop** (`GOTO`/`PATT`/`REPT` in `.s`) or a **sample loop** (flag `0x40`/loop start).
2. For a song loop, edit the `.s` control flow and labels.
3. For a sample loop, edit the sample/SF2 loop points.
4. Import All, Save, listen.

Do not "fix" a sample loop by adding silence to the WAV. That changes the PCM and may move the loop relative to the audio.

### Recipe H: replace a sound effect

Sound effects are songs too. They may use:

+ a short sample Program;
+ a PSG Program;
+ a different bank from the music.

Find the song by name/id, check its bank, and edit the corresponding Program/sample. Do not assume the sound effect is in the same bank as the level music.

### Recipe I: restore the original

For a song that is still a WL4Editor custom chunk:

1. Delete `overrides/songs/<id>.s` if it exists.
2. Press **Import All**.
3. Confirm the tree shows `Restore` and the Song panel shows `Restore vanilla (staged)`.
4. Press **Save**.

Import All only stages the restore. Save invalidates the custom song chunk and writes the original Song Table entry from `base/soundmanifest.json`. No assembly is required for this path.

This works only when the original vanilla bytes are still in the ROM. If the vanilla data was overwritten in place, the entry restore cannot recover it; use a backup or a clean ROM.

Other undo rules:

+ before Save: **Cancel** discards staged edits;
+ after Save: restore the ROM/project backup;
+ samples and programs do not have an entry-level undo; restore their base/override or backup.

There is no general undo after Save.

---

## 4. Troubleshooting

| Symptom | Likely cause | What to do |
|---|---|---|
| Export All refuses | Staged sound changes | Save or cancel them first. |
| Import says `No changes` | Edited `.mid` | `.mid` is export-only; edit `.s`. |
| Import says `No changes` | Wrong project folder | Use the default `<rom>_sound` folder or pass the right one. |
| Import says `No changes` | WAV/PSG/SF2 hash matches | Make sure the file actually differs; check the manifest path. |
| `.s` save fails | ARM EABI missing/wrong | Configure the `bin` folder in the Patch Manager. |
| `.s` save fails | Bad label/track count | Keep the exported header/labels; change bytes incrementally. |
| Save fails with "bank outside ROM" | Corrupt/oversized project data | Restore a backup; check the bank/model. |
| Save fails on a key split | Too many sub-voices/unsupported layout | Reduce zones or use an existing compatible layout. |
| New SF2 preset skipped | Target Program used or out of bank data | Choose an unused in-range slot. |
| PSG change seems ignored | Bank not used by any non-empty song | Check the song's bank; edit a used bank. |
| Sample sounds wrong | WAV sample rate/pitch mismatch | GBA pitch is preserved; adjust voice pitch deliberately. |
| Sample clicks | Loop point/PCM mismatch | Fix the loop; do not just add silence. |
| Instrument is wrong | Wrong bank/Program | Check song header bank and track `VOICE`. |
| Whole song is silent | Bank/Program/sample pointer issue | Revert and test one change at a time. |
| SF2 preset missing | PSG Program | PSG is not exported to SF2; use `overrides/psg.json`. |
| MIDI sounds different | Lossy export/PSG/SF2 preview | MIDI is not the game; use it for notes only. |
| Changed count is large after a tiny edit | Shared sample/Program or new sample | Expected if the data is shared; check details. |
| Bank chunk not created | Bank unused by songs | Expected; the writer skips unused banks. |

### 4.1 "The importer says changed, but the game sounds the same"

Check in this order:

1. Did you press **Save**, not just Import All?
2. Did the ROM reload after Save?
3. Is the song id the one the game actually plays?
4. Does the song use the bank/Program you edited?
5. Is the sample/PSG change overridden by another layer (WAV vs SF2, track volume, etc.)?
6. Are you testing a different ROM copy?

### 4.2 "The song is silent after a save"

Do not keep saving over it. Restore the backup, then:

+ confirm the `.s` still has its track labels and header;
+ confirm the bank pointer in the Song header was patched;
+ confirm the track pointers are inside the new chunk;
+ check whether the bank was rebuilt and whether the Song header points at it.

A silent song is usually a pointer problem, not a volume problem.

### 4.3 "I ran out of space"

WL4Editor writes custom data into free RATS space. Large sample/bank changes can consume a lot. The retail ROM is finite.

Options:

+ remove unused overrides/samples or Programs if safe;
+ use smaller samples;
+ restore a clean ROM and re-apply only the needed changes;
+ avoid rewriting all samples unless a new sample requires it.

Always keep a clean ROM.

---

## 5. Sappy, MIDI, and the boundary of this tool

Sappy is a general GBA music editor. WL4Editor's Sound Manager is a WL4-specific project tool.

The division of labour is:

| Task | Better tool |
|---|---|
| Understand the whole WL4 sound project | Sound Manager |
| Edit song bytecode | `.s` in a text editor |
| Read/transcribe music | MuseScore + exported MIDI |
| Edit sampled instruments | Polyphone + SF2 |
| Edit raw PCM | Audacity + WAV |
| Edit PSG raw records | `overrides/psg.json` |
| Create a MIDI and compile it to M4A | Sappy/`mid2agb` |
| Save everything into WL4 chunks | Sound Manager |

Sappy-family features such as pattern/repeat commands, memory accumulation, PSG voices, key splits, drum kits, priority, echo, and ADSR all have counterparts in the WL4 data. The Sound Manager exposes the WL4 side; it does not try to be a full Sappy replacement.

A useful hybrid workflow:

1. Use Sappy/`mid2agb` to experiment with a MIDI-to-M4A conversion.
2. Export the resulting song from WL4Editor to `.s`.
3. Use that `.s` as a template.
4. Continue editing in the Sound Manager project.

Do not assume a `.s` produced by another tool is directly importable. Adapt the header, labels, and metadata first.

---

## 6. Current limits

These are real limits of the current implementation, not things you can fix by retrying:

+ complex key-split layouts that need more sub-voice slots than the bank holds are skipped with a warning;
+ a new SF2 preset can only occupy an unused, in-range Program slot and becomes a simple sample Program;
+ new banks are not created;
+ PSG is edited as raw bytes, not synthesized from scratch;
+ ADSR conversion is approximate;
+ changing an SF2 sample rate does not automatically change the GBA pitch;
+ `.mid` is export-only; there is no built-in MIDI import;
+ a raw `mid2agb` source with a structurally valid header at the end or in `.rodata` is normalized at compile time;
+ running-status notes and commands are decoded; genuinely unknown bytes remain raw `.byte` fallback;
+ generated vanilla `.s` files contain descriptive `@ bar` comments; these are comments, not labels, and do not affect the assembled bytes;
+ `PATT`/`REPT` are never generated automatically, but explicit ones are preserved and compiled;
+ SF2 cannot represent PSG;
+ SFZ is not implemented;
+ banks unused by non-empty songs are not rewritten;
+ the first save after adding a sample rewrites all sample chunks to establish stable ids;
+ Export All rebuilds `base/` and never deletes or overwrites `overrides/`.
+ a custom song without an override can be restored to vanilla only when its original bytes are still present in the ROM; an in-place overwritten song is not recoverable by entry restore.

Knowing these limits is part of using the tool well. Most "bugs" reported by new users are one of these boundaries, not corruption.

---

## 7. A final safe workflow

For every serious edit:

1. Copy the ROM.
2. Export a clean project.
3. Copy the project folder.
4. Change one layer at a time: song, then sample, then instrument, then PSG.
5. Import All.
6. Read the counts and warnings.
7. Save.
8. Listen.
9. Export again if you need fresh generated files; overrides are preserved.
10. Keep the backup until the hack is finished.

That is slower than editing everything at once, but it makes every failure explainable.

---

## 8. Which file should I change?

Use this table before editing. The short rule is: **change the source layer that owns the value, then run Import All and Save once.**

| Goal | Edit this | Leave alone |
|---|---|---|
| Song notes, tempo, pan, volume, `VOICE` changes, loop commands | `overrides/songs/<id>.s` | `base/songs/<id>.mid` (export-only), manifest hashes |
| Song bank, display name, `ms`, `me` | Sound Manager fields | the song header's bank placeholder; the writer fills it |
| Song priority, echo | the `.s` header `.byte` row | project metadata fields |
| Sample PCM/audio | `overrides/samples/<id>.wav` | the sample's GBA pitch, loop flag, and loop start are not reliably changed by WAV metadata |
| Sample loop flag/start or GBA pitch | the SoundFont/sample parameters (or a future sample-property editor); do not infer them from the WAV sample rate | `base/soundmanifest.json` hashes and addresses |
| Instrument zone, key range, pan, ADSR, drum/key-split layout | `overrides/soundfont/WL4.sf2` | `overrides/psg.json` |
| Preset bank/program assignment | `overrides/soundfont/WL4.sf2` | song `.s` bank metadata unless you intentionally move the song |
| PSG program or sub-voice | `overrides/psg.json` | `overrides/soundfont/WL4.sf2` |
| New sample | export the project, add the sample to the SF2/new-sample path, then Import All | manifest ids/hashes; let the exporter write them |
| New simple sample Program | use an unused in-range Program slot via the SF2 import path | existing key-split/drum tables you do not understand |
| Song name only | Sound Manager Name field | manifest `name` (updated on Save) |
| ROM addresses, SHA-1, track addresses, sample ids, bank bases | nothing; these are generated/read-only | every one of them |

Important consequences:

+ **A song edit does not require touching samples or the SF2.** Import only the song `.s`, then Save.
+ **A sample edit does not require touching songs.** The song's `VOICE` still selects the same Program; the Program's sample pointer is rebuilt.
+ **An instrument edit belongs in the SF2.** Changing a WAV does not change key ranges, ADSR, pan, or key splits.
+ **A PSG edit belongs in `overrides/psg.json`.** SF2 cannot represent PSG, so do not try to force it into the SoundFont.
+ **`base/soundmanifest.json` is generated index data.** Do not hand-edit `sHash`, `wavHash`, `soundfont.hash`, `romAddress`, or ids. If you rename a file, use the exporter or update the manifest deliberately and re-export.
+ **Project metadata is in the manifest and Sound Manager.** The `.s` contains no `@ wl4-*` comments; name/bank/`ms`/`me` are project fields, while priority/echo are header bytes.
+ **Deleting is not the same as replacing.** See Part 1 for the fixed tables and the missing garbage collector. Prefer replacing or unreferencing an object over deleting it.

A safe single-change workflow is:

1. Back up the ROM and project folder.
2. Edit exactly one layer from the table.
3. Import All and read the changed counts/warnings.
4. Save.
5. Test in mGBA/BizHawk.
6. Export again if you want a clean baseline.

---

Continue with [Part 4: Replacing Song 672 with a MIDI](tutorials.html#sound-manager-4.md), then [Part 5: Safe Re-export, Selected Actions, and MIDI to `.s`](tutorials.html#sound-manager-5.md), or go back to [Part 1](tutorials.html#sound-manager-1.md) / [Part 2](tutorials.html#sound-manager-2.md).
