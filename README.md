# Zabi Islamic — content repository

Offline-first content for the Zabi Islamic user and admin apps. This repo
holds only JSON content (no app code, no credentials, no media binaries —
large media is hosted externally, e.g. Archive.org, and referenced by URL).

## Structure

- `manifest.json` — index of every module: version, relative path,
  SHA-256, size in bytes and record count. Apps fetch this first, compare
  versions/checksums, then download only changed module files.
- One JSON file per module (e.g. `dua/dua.json`, `dhikr/dhikr.json`,
  `asma-ul-husna/names.json`, `quran/chapters.json`). Every module file
  uses the same envelope:

  ```json
  {
    "schema_version": 1,
    "module": "dua",
    "version": 1,
    "generated_at": "2026-12-18T00:00:00Z",
    "source": "legacy-seeder:DuaSeeder.php",
    "items": [
      {"title": "...", "id": "dua_000001", "is_published": true,
       "sort_order": 1, "updated_at": "2026-12-18T00:00:00Z"}
    ]
  }
  ```

- `changelog/versions.json` — human-readable content version history.

## Publishing

Content is normally edited in the admin app, which publishes atomically:
it writes the changed module files and a regenerated `manifest.json`
(with real SHA-256/size/count per module) in a single Git commit, so the
user app never sees a manifest pointing at missing or half-written files.
Manual edits are possible: change a module file, bump its `version` and
the manifest `content_version`, recompute its `sha256`/`size_bytes`/`count`
in `manifest.json`, and add a changelog entry — all in one commit.

Record rules: keep `id` stable once published (apps key bookmarks and
favorites on it), set `is_published: false` to withdraw a record, and
never reuse an id for different content.

## Provenance

Version 1 was extracted from the legacy Zabi Islamic package's seeders and
bundled Quran assets by `tools/extract_seed.py` in the app monorepo.
Modules with no verified source data (hadith, Islamic names, blog, surah
audio, media) start empty and are filled through the admin app's import —
no religious text in this repo was generated or invented.
