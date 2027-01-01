# Addon registry listing template
(Last edited: 1/1/27 )

Replace every value with your own, then submit a push request for this repo after a review it will be added.

After it is approved inside the app.
It should appear in the Scar Core Browse tab loads this repo index.

## Required fields

| Field | What to put |
|---|---|
| `id` | Reverse-DNS id that matches `manifest.json` (`net.redscar.sprite-extractor`) |
| `name` | Title shown in the row and on the addon page |
| `version` | Release number (`1.0.0`). Must match the zip you publish |
| `api_version` | `1` |
| `download_url` | download URL of the `.zip`.  |
| `sha256` | Lowercase hex SHA-256 of those zip bytes (64 characters) This is to verify the file downloaded correctly |

## Catalog fields (Browse UI)

| Field | What to put |
|---|---|
| `category` | One of: `importer`, `converter`, `tool`, `process`, `utility` |
| `updated_at` | ISO-8601 time of this release (`2026-12-31T00:00:00Z`). Browse sorts by this |
| `description` | Short plain text. Shown on the row (two lines) and in full on the addon page |
| `screenshots` | Up to **8** HTTPS PNG or JPEG URLs. First image is the row thumbnail |
| `author` | Credit line |
| `icon_url` | Optional square icon if you have no screenshots |
| `homepage` | Optional project or docs URL |
| `min_app_version` | Oldest Scar Core version that can run this addon |
| `capabilities` | Display badges only (`page:…`, `importer:…`, `converter:…`, `tool:…`, `export_hook:…`) |
| `size_bytes` | Zip size in bytes (number, or `null`) |
| `signature` | Leave `null` (reserved) |

## Category guide

| `category` | Use when the addon is mainly |
|---|---|
| `importer` | New import formats |
| `converter` | Export / format conversion |
| `tool` | A workbench page or batch tool (WASM) |
| `process` | A native process plugin (`plugin.exe`) |
| `utility` | Anything else |

## How to get a SHA-256?

Windows PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 .\your-addon-1.0.0.zip | Select-Object -ExpandProperty Hash
```

Lowercase the hex string before pasting.

macOS / Linux:

```bash
shasum -a 256 your-addon-1.0.0.zip
```

## Screenshots

Host images next to the registry (for example `screenshots/<addon-id>/1.png`) and use `https://raw.githubusercontent.com/…` URLs. Keep each image a normal screenshot, not a 4K image — the index plus images are fetched when users open Browse Large images will slow the loading of the page.
