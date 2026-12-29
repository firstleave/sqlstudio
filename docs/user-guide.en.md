# SQL Studio — User Guide

The complete operating manual: installation, opening huge files, everyday tasks, licensing and transfers, troubleshooting.

- Version: 1.7.29
- Platform: Windows 10 (1809+) / Windows 11, 64-bit
- Website: <https://sql.stormyz.cn>
- 中文版：[user-guide.zh-CN.md](user-guide.zh-CN.md)

---

## 1. Install and first run

1. Download `SQLStudio-1.7.29.exe` (36.2 MB, single file, no installer).
2. Put it somewhere permanent, e.g. `C:\Program Files\SQL Studio\`. Not a temp download folder — updates and backups assume a stable path.
3. Double-click. SmartScreen shows a warning: **More info → Run anyway**.
4. If Defender blocks it, see "If Microsoft Defender blocks or deletes it" in the [README](README.md).
5. The first launch starts a **7-day full-feature trial**. No signup needed.

WebView2 is normally already present on Windows 11 and almost all Windows 10 systems. If a minimal install complains it is missing, install the Microsoft Edge WebView2 Runtime once.

## 2. The interface

A three-column workspace:

- **Left** — statement categories (CREATE TABLE / INSERT / UPDATE / DELETE / ALTER / indexes / other / SET variables). Pick a category to switch views; below it is the statement list with filtering, sorting and paging.
- **Center** — statement detail. Read-only highlighted view by default; click *Edit* to modify in place, then *Save* writes it back to the file.
- **Right / top** — file overview (size, statement count, table count), search box, task progress.

Shortcuts: `Ctrl+F` focuses search, `Ctrl+S` saves the current edit. You can drag a file straight into the window, or click *Open* in the toolbar.

## 3. Opening a large file

1. Drag `.sql` / `.sql.zip` / `.sql.gz` into the window, or choose it via *Open*.
2. A progress bar appears while the index is built. A 1 GB file typically takes 4–7 seconds; 10 GB takes tens of seconds depending on disk. **Do not click open repeatedly** while indexing.
3. When indexing finishes, the header shows total statements and table count. From then on everything is read on demand — the file is re-read only for the statement you are looking at.
4. Reopening the same file hits the index cache and is near-instant. The cache invalidates automatically when the file changes (size or modification time).

When it is the right tool: you want to export one table's data, change a batch of values, or see what is inside the dump. If you only need to find one line of text, `ripgrep` is faster.

## 4. Everyday tasks

### 4.1 Editing a single statement

Select a statement in the list → read it in the center pane → *Edit* → change → *Save*. Saving is a **streaming rewrite**: write a temp file, then atomically replace, keeping a `.bak` of the original. You therefore need free disk space close to the size of the file.

Statements over 128 MB load only the first 128 MB for viewing, to keep the UI responsive. Those giant `INSERT` statements are usually better handled with bulk edits or sharded export than by hand.

### 4.2 Bulk-editing a table's fields

1. Toolbar → *Bulk edit*.
2. Choose the target table (recognized from the intersection of `CREATE TABLE` and `INSERT` statements).
3. Build conditions: multiple rows, AND/OR between them, 14 operators (`= != > >= < <= like not like in not in is null is not null between regex`).
4. Choose an action: set value, find/replace, add/subtract/multiply, upper case, lower case, trim, add prefix, add suffix, copy another column, set NULL, set empty.
5. Optionally limit rows (only the first N matches).
6. **Click *Preview* first.** Compare before/after, then execute.
7. Output: save as a new file (recommended for the first run) or overwrite in place (automatic `.bak`).
8. Open the result file to verify.

### 4.3 Exporting to CSV or SQL

Select a table or several statements → *Export* → CSV or SQL. CSV is generated directly from the parsed `INSERT` rows with a header, never touching a database server — so the size of the dump does not matter.

### 4.4 Fixing mojibake

Toolbar → *Charset repair*. Choose the suspected source and target encodings, preview a few matches, then process the whole file. Common cases: UTF-8 read as Latin-1 and re-encoded (double encoding), GBK data written as UTF-8.

### 4.5 Direct database access

Create a connection under *Connections* with host, port, database and credentials. MySQL/MariaDB, SQL Server, Oracle, PostgreSQL and SQLite are supported. You can run queries and write query results or file contents into the target database.

Enterprise also offers **SSH tunnel**: enter the jump host address and credentials; the client opens a temporary local port and forwards through the jump host, which connects to the database with its own network identity. Note that the **database host must be the address as seen from the jump host** — use `127.0.0.1` when the database lives on the jump host itself. If the jump host disables `AllowTcpForwarding`, authentication succeeds but forwarding fails.

Connection failures come with a built-in Chinese troubleshooting checklist: wrong credentials, key-only sshd, 2FA, source IP restrictions, refused connections, timeouts, DNS. To check whether the client is at fault, run `ssh user@host -p port` in your own terminal and compare.

### 4.6 Sharded export and resumable import

To split a giant dump into importable pieces, use *Sharded export* by statement count or byte size. Before importing, run *Import pre-check* to inspect target charset, storage engine and primary-key conflict risk. If an import is interrupted, resume from the last shard.

### 4.7 Desensitization and diffing (Pro)

- **Masked test database** — replace names, emails, phone numbers and ID numbers with fake values, producing a database you can hand to QA or an external contractor.
- **Schema diff** — compare two schemas and emit an executable `ALTER` sync script.
- **Data diff** — compare two files or two tables row by row.

### 4.8 AI assistant (Pro)

In the statement detail pane, *AI* explains the current statement, drafts SQL, or suggests masking rules. It uses a local Ollama model by default; you can point it at your own online provider endpoint and key in settings. **Nothing is sent unless you configure it.**

## 5. Licensing, transfers and refunds

Everything lives under `Settings → About & License → License / Transfer`.

- **Activation**: enter a license code, or paste your machine code into the web activation page to receive one.
- **Machine code**: copyable from the settings page. Derived from stable system identifiers only — no MAC address, no removable or virtual device data.
- **Transfer** (max 2 per rolling 30 days): on the old machine click *Unbind this machine* → a transfer code is emailed to the purchase address → on the new machine enter the purchase email plus the transfer code → the license is fetched and activated automatically. The old license is revoked immediately; seat count is unchanged.
- **Refunds**: submit a request in the app with a reason → human review → on approval the machine is unbound, the payment is refunded to the original method, and an email is sent. A rejection arrives by email with the reason, and the license keeps working.

## 6. Performance and limits

| Item | Notes |
|---|---|
| Index speed | roughly 100–300 MB/s, depending on disk and CPU |
| Memory | stays essentially flat while indexing and browsing; does not grow with file size |
| Single-statement view cap | 128 MB (anything beyond is handled by bulk operations only) |
| In-place write | needs free disk space close to the file size (temp file + backup) |
| Archives | `.zip` / `.gz` read directly, but index speed is bounded by decompression |
| Concurrency | handle one large file at a time to avoid disk contention |

## 7. Troubleshooting

**Stuck at 0% while opening** — the file is on a spinning disk or a network share; copy it to a local SSD first. A file locked by another process also stalls indexing.

**Out-of-memory message** — this should not happen. Check whether *Load all* is enabled while rendering a huge statement in bulk edit, or reduce the preview row count.

**Save failed** — not enough disk space, or the original file is locked by Excel/an editor. Close the locking program and retry; the `.bak` is intact.

**No transfer code received** — check spam first, and make sure you entered the **email used for the purchase** (not a signup address). Codes are valid for 30 minutes; just unbind again after that.

**Transfer says no seats available** — the old machine never released its seat. Go back to the old machine, click *Unbind this machine*, then bind on the new one.

**"License already in use"** — one code per machine. Use the transfer flow instead of re-entering an old code on a new machine.

## 8. Feedback

Email **xuchunjian82@gmail.com**, or open an issue in the GitHub repository. Include the version (visible in Settings), the file size and statement count, your Windows version, and steps to reproduce. **Never send real business data** — a masked sample or the first few thousand lines is enough.
