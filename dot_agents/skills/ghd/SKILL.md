---
name: ghd
description: "Control Ghost Downloader through the ghd CLI to probe URLs or torrents, add downloads, inspect tasks, wait for completion, and pause, start, or remove tasks. Use only when the user explicitly mentions Ghost Downloader or ghd. Do not use merely because a task involves downloading files."
---

# Ghost Downloader (`ghd`)

`ghd` controls the Ghost Downloader desktop app from the terminal. It handles HTTP/HTTPS, BitTorrent/magnet, eD2k, FTP, M3U8/DASH streams, local `.torrent` files, and supported site links (such as YouTube, Bilibili, arXiv, GitHub, and HuggingFace) using Ghost Downloader's configured headers, mirrors, and client profiles.

Use `ghd` only when the user explicitly mentions `ghd` or Ghost Downloader. Do not route ordinary downloads (`curl`, `git`, `uv`, etc.) through `ghd` on your own initiative.

## Check availability and sandbox constraints

Verify that `ghd` is installed on `PATH`:

```bash
command -v ghd
```

If missing, tell the user to install or enable it in Ghost Downloader (**Settings -> Command Line Tool**) and stop.

`ghd` communicates with the primary Ghost Downloader instance over a local user IPC socket (`QLocalSocket`) and launches Ghost Downloader silently in the background (`--silence`) if it is not running. Even `ghd --help` and `ghd --version` go through that IPC channel.

- **Sandboxed agent execution**: Restricted command sandboxes (macOS Seatbelt, Linux sandboxes) typically block local IPC sockets outside the workspace, causing `ghd` to exit `1` with:
  ```json
  {"error": {"code": "instanceUnavailable", "message": "Ghost Downloader did not reply. Check GhostDownloader.log."}}
  ```
  When running inside a sandboxed coding agent, run `ghd` commands outside the sandbox (requesting escalated permissions) instead of treating `instanceUnavailable` as a Ghost Downloader crash. Only inspect `GhostDownloader.log` if `instanceUnavailable` persists outside the sandbox.

## Learn the live CLI and output contract

The installed binary is the authority for flags and subcommands:

```bash
ghd --help
ghd <command> --help
```

Every subcommand (except `-h/--help` and `--version`) writes **exactly one JSON object** to stdout — pretty-printed on a TTY, compact when piped or captured:

- Success: `{"result": ...}`
- Failure: `{"error": {"code": "...", "message": "..."}}`

Exit codes:

- `0`: success (for `wait`, **all** waited tasks reached `completed`)
- `1`: operation failed (inspect the JSON output for `error` or per-task status/errors)
- `2`: CLI usage error (`{"error": {"code": "usage", "message": "..."}}`)

Read `taskId`, `status`, file `index`, `outputFolder`, and `error` fields directly from the JSON response rather than predicting them. Relative local inputs (such as `./file.torrent`) and relative `-o/--folder` paths resolve against the caller's working directory (`cwd`).

## Core workflows

### Preview a URL or torrent without adding a task

Use `probe` before downloading torrents, magnet links, playlists, or multi-file pages when file selection or size inspection is needed:

```bash
ghd probe "https://example.com/archive.torrent"
ghd probe -H "Referer: https://example.com/" "https://example.com/stream.m3u8"
```

`probe` returns the resolved name, size, and `files` entries (`index`, `relativePath`, `size`, `isSelected`) without creating a task.

### Add and start downloads

```bash
# Single download into an explicit directory
ghd add "https://example.com/model.safetensors" -o ./data

# Custom filename and repeatable request headers (single URL only for --name)
ghd add "https://example.com/video.mp4" -o ./data --name lecture-01.mp4 \
  -H "Referer: https://example.com/" \
  -H "User-Agent: Mozilla/5.0"

# Select specific file indexes from `ghd probe` (single URL only for --select)
ghd add "./bundle.torrent" --select 0,3,5 -o ./downloads

# Batch add multiple URLs
ghd add "https://example.com/part1.zip" "https://example.com/part2.zip" -o ./data
```

Key options on `ghd add`:

- `-o, --folder FOLDER`: output directory (defaults to the folder configured in Ghost Downloader). Pass `-o` explicitly when saving into a project directory; never target `/tmp` for files meant for the user.
- `--name NAME`: override output filename (**single URL only**).
- `--select INDEXES`: comma-separated file indexes from `probe`, e.g. `0,3,5` (**single URL only**; defaults to files marked `isSelected` by `probe`).
- `-H, --header 'NAME: VALUE'`: custom request header; repeatable.
- `--conflict {keep,overwrite}`: conflict policy when the target name already exists (`keep` by default).

### Wait for tasks to finish

Do not poll `ghd tasks` in a `sleep` loop. Block with `ghd wait`:

```bash
ghd wait tsk_0123
ghd wait tsk_0123 tsk_0456
```

`wait` blocks until every specified task stops downloading (leaves `waiting`/`running` by completing, failing, pausing, or being removed). It exits `0` only if all specified tasks completed, and exits `1` otherwise while reporting final task states in JSON. Set an appropriate command timeout or run `ghd wait` as a background command when downloading large files.

### Inspect and manage existing tasks

```bash
# List all tasks or filter by status: waiting, running, paused, completed, failed
ghd tasks
ghd tasks -s running

# Show one task with its file list
ghd task tsk_0123

# Pause, resume/retry, or remove tasks
ghd pause tsk_0123
ghd start tsk_0123
ghd remove tsk_0123
ghd remove --delete-files tsk_0123
```

- `pause` stops `waiting` or `running` tasks; steps that do not support pausing fail with `cannotPause`.
- `start` resumes `paused` tasks or retries `failed` tasks.
- `remove` deletes the task record and **always deletes unfinished files**. Passing `--delete-files` **also deletes completed files** from disk.

## Safety rules

- Do not pause, restart, or remove pre-existing tasks you did not create in the current session unless the user explicitly asks.
- Keep the default `--conflict keep` unless the user explicitly wants existing files overwritten (`--conflict overwrite`).
- Treat `ghd remove` as destructive to partial downloads and `ghd remove --delete-files` as destructive to completed downloads; confirm with the user before deleting completed files or removing tasks you did not start.
