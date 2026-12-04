# WWE '12 CAWs

Every CAW here was exported with iMrBurn's [WWE '12 PC port](https://github.com/iMrBurn/wwe12-pc) as a `.wwe12caw` file. Download files from [Releases](https://github.com/Python840/CAWchive/releases) and import them on the Mod Maker's **CAW** page.

| CAW | Creator | Exported with | Custom logos | Download |
|-----|---------|---------------|--------------|----------|

The first batch is being added. Have one? [Submit a CAW](https://github.com/Python840/CAWchive/issues/new?template=submit-caw.yml).

## Entry format

The same entries are kept in [`index.json`](index.json) so tools can read the archive. Each entry looks like this:

```json
{
  "id": "scorpion",
  "name": "Scorpion",
  "creator": "unknown",
  "origin": "rebuilt",
  "game": "WWE '12",
  "port_version": "1.5.0",
  "custom_logos": "yes",
  "file": "scorpion.wwe12caw",
  "release": "wwe12-batch-001",
  "sha256": "...",
  "screenshot": "screenshots/scorpion.png",
  "added": "2026-12-04"
}
```

| Field | Meaning |
|-------|---------|
| `id` | Unique, lowercase, no spaces. |
| `creator` | Original creator's name or gamertag, or `unknown`. |
| `origin` | `original` (made by the submitter), `recovered` (from an old save) or `rebuilt` (remade by hand). |
| `port_version` | Port version the file was exported with. |
| `custom_logos` | `yes`, `no` or `unknown`. Custom logos may not survive export yet. |
| `release` | Release the file is attached to. |
| `sha256` | Checksum of the `.wwe12caw` file, used to spot duplicates. |
