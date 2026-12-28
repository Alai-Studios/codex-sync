# Codex Sync GitHub Action

A GitHub Action that intelligently syncs files from your repository to a Spark Codex. It compares local files with existing Codex content and only uploads changes.

## Features

- **Content diffing**: Compares each file's SHA-256 with the hash stored on its Codex record (`document_metadata.sha256`), so generated files and fresh checkouts don't look changed
- **Minimal API calls**: Only uploads new or changed files; a run with no changes makes no writes
- **Self-cleaning**: Removes old versions and duplicate records of a file after its new version uploads
- **Dry run mode**: Preview changes before applying
- **Multiple file types**: Supports PDF, Markdown, images, audio, and video

## Usage

### Basic Usage

```yaml
name: Sync Docs to Codex

on:
  push:
    branches: [main]
    paths:
      - 'docs/**'

jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: Alai-Studios/codex-sync@v1
        with:
          spark_api_key: ${{ secrets.SPARK_API_KEY }}
          codex_id: 'cdx_your-codex-id'
          directory: 'docs'
```

### Full Example with All Options

```yaml
- uses: Alai-Studios/codex-sync@v1
  with:
    spark_api_key: ${{ secrets.SPARK_API_KEY }}
    codex_id: 'cdx_your-codex-id'
    directory: 'docs'
    api_base_url: 'https://api.spark.my.alaispark.app'
    file_extensions: 'md,mdx,pdf,png'
    dry_run: 'false'
    delete_removed: 'true'
```

## Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `spark_api_key` | Spark API key with `contents:write` permission | Yes | - |
| `codex_id` | Target Codex ID (e.g., `cdx_abc123...`) | Yes | - |
| `directory` | Directory to sync (relative to repo root) | Yes | - |
| `api_base_url` | Spark API base URL | No | `https://api.spark.my.alaispark.app` |
| `file_extensions` | Comma-separated file extensions to sync | No | `pdf,txt,md,mdx,png,jpg,jpeg,webp,gif,mp3,mp4` |
| `dry_run` | Preview changes without applying | No | `false` |
| `delete_removed` | Delete Codex files not in repo (old versions of files still in the repo are always removed) | No | `true` |

## Outputs

| Output | Description |
|--------|-------------|
| `files_added` | Number of new files uploaded |
| `files_updated` | Number of files updated |
| `files_deleted` | Number of files deleted |
| `files_unchanged` | Number of unchanged files |

## Diff Output

The action prints a clear diff summary before syncing:

```
════════════════════════════════════════════════════════════
                     Codex Sync Diff
════════════════════════════════════════════════════════════

 + ADD (2 files)
   • getting-started.md
   • api-reference.md

 ↻ UPDATE (1 file)
   • installation.md

 - DELETE (1 file)
   • deprecated-guide.md

 ✗ CLEAN UP (1 old versions or duplicates)

 = UNCHANGED (5 files)

════════════════════════════════════════════════════════════

📊 Summary: 9 total | +2 | ↻1 | -1 | =5 | ✗1 old
```

## Supported File Types

| Type | Extensions |
|------|------------|
| Documents | `.pdf`, `.txt`, `.md`, `.mdx` |
| Images | `.png`, `.jpg`, `.jpeg`, `.webp`, `.gif` |
| Audio | `.mp3` |
| Video | `.mp4` |

## Requirements

- **API permissions**: Service client needs `contents:write` permission on the organization
- **Runner tools**: Requires `curl`, `jq` 1.6+, and `sha256sum` (pre-installed on GitHub runners)

## Upgrading from v1.4 or earlier

Records uploaded by earlier versions carry no hash, so the first run re-uploads every file once and removes the old records (including duplicates those versions left behind). Later runs only touch files whose content changed.

## Getting a Spark API Key

1. Go to your Spark admin dashboard
2. Navigate to Settings → API Keys
3. Create a new service client with `contents:write` permission
4. Copy the access key and add it as a repository secret

## License

MIT
