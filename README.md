# SQL Studio

**A `.sql` file too large to open? Open multi-GB SQL dumps without freezing your machine.**

SQL Studio is a Windows desktop tool for working with very large MySQL dumps and `.sql` scripts — 5 GB, 20 GB, 60 GB, whatever your production copy turned into. It streams the file instead of loading it into memory, so opening a 10 GB dump takes seconds, not an out-of-memory crash. Nothing is imported into a database server, and your data never leaves your PC.

- Website: <https://sql.stormyz.cn>
- GitHub releases: <https://github.com/firstleave/sqlstudio/releases>
- Direct download: [latest release](../../releases/latest) · [official mirror](https://sql.stormyz.cn/download/SQLStudio-1.7.31.exe)
- 中文说明: [README.zh-CN.md](README.zh-CN.md)
- **Demo video (2:38, English narration with EN/CN subtitles): [a 15 GB dump nobody can open → index, search by value, replace preview, masking, 0 ms reopen](../../releases/download/v1.7.31/SQLStudio-demo-EN.mp4)** · or watch on the [website](https://sql.stormyz.cn/#demo)

[![Watch the 2:38 demo: a 15 GB dump nobody can open](../../docs/demo-poster.jpg)](https://sql.stormyz.cn/#demo)

> This repository is the **download mirror and release notes** for SQL Studio. The application itself is distributed as a signed-free single `.exe`; source code is not hosted here.

---

## Download

| | |
|---|---|
| Current version | **1.7.29** |
| File | `SQLStudio-1.7.31.exe` |
| Size | 37,924,864 bytes (36.2 MB) |
| SHA-256 | `0699c08d182bde34e25302b2d716b6c0465ea96a8414e007a7063b44f23f14f9` |
| Platform | Windows 10 (1809 or later) / Windows 11, x64 |
| Requirements | Microsoft Edge WebView2 Runtime (preinstalled on Windows 11 and almost all Windows 10 systems) |

Grab the `.exe` from [Releases](https://github.com/firstleave/sqlstudio/releases) or from the official site. No installer, no background services, no account required to try it.

## First run: Windows will warn you

The executable is **not code-signed** (a code-signing certificate costs a few hundred dollars a year, and this is a small independent product). Windows SmartScreen therefore shows a blue warning the first time you run it:

1. Click **More info** (the small text under "Windows protected your PC").
2. Click **Run anyway**.

This message means "this publisher has no certificate on file" — it does not mean a virus was found.

## If Microsoft Defender blocks or deletes it

Some Defender installs flag the file on first download. Two steps to recover:

1. **Windows Security → Protection history** → find the blocked item → **Actions** → **Allow on device**.
2. If the file was already removed: open **Protection history**, select the entry, click **Restore**. Then add the executable folder under **Windows Security → Virus & threat protection → Manage settings → Exclusions → Add an exclusion → Folder**.

## Verify the download

Every release publishes its SHA-256 above and in the release notes. After downloading, compare:

```powershell
Get-FileHash .\SQLStudio-1.7.31.exe -Algorithm SHA256
```

```bat
certutil -hashfile SQLStudio-1.7.31.exe SHA256
```

The output must match the published value exactly. If it does not, delete the file and download again from this repository or the official site.

## Known false positives

A handful of engines report this build as malicious. These are machine-learning heuristics reacting to an unsigned, self-contained Go binary — not a detected threat:

| Engine | Verdict |
|---|---|
| Microsoft Defender | `Trojan:Win32/Wacatac.B!ml` |
| Trapmine | `Malicious.high.ml.score` |

Both have been reported to the vendors as false positives. Supporting facts: the executable contains no packer, no obfuscation, no network listener, no auto-start entry, and no code that writes outside its own data directory. It reads the `.sql` file you open and writes only where you tell it to.

If your scanner still refuses, allow it via the steps above or submit the file to your vendor with the SHA-256 listed here.

---

## What it actually does

**Built for the file, not for the server.** The common case is a dump you received and cannot open: too big for a text editor, too slow to import just to look at one table.

- **Instant index** — scans a dump in streaming 8 MB chunks and records the byte offset, length and line number of every statement. A 1.26 GB dump with 1,520 statements indexes in roughly 4–7 seconds on a normal desktop; a second open reuses the cache and is near-instant.
- **Browse by statement type** — `CREATE TABLE`, `INSERT`, `UPDATE`, `DELETE`, `ALTER`, indexes, `SET` variables and everything else in separate views, with filtering, sorting and paging.
- **Read and edit in place** — open one statement, edit it with highlighting, save it back with a streaming rewrite; the original is kept as `.bak` next to the file.
- **Bulk field edits** — pick a table, build conditions (AND/OR, 14 operators), then apply one of 12 actions (set value, find/replace, add/subtract/multiply, upper/lower case, trim, prefix, suffix, copy column, set NULL, set empty). Preview before/after, then write to a new file or overwrite, with row limits.
- **Find and replace** — plain text or regex, case sensitivity, restricted to statement types or tables, preview matches first.
- **Export** — a whole table or selected statements to SQL, or straight to CSV (parsed from `INSERT` rows, with a header row) without ever importing.
- **Data dictionary** — export table and column structure to Markdown/CSV for documentation or handover.
- **Charset repair** — fix mojibake (double-encoded UTF-8, GBK/Latin-1 mixups) across the dump.
- **Direct database access** — run queries and write results against MySQL/MariaDB, SQL Server, Oracle, PostgreSQL and SQLite when you do want a live connection.
- **Compressed input** — read `.sql.zip` and `.sql.gz` directly, no manual unpacking.
- **Sharded export and resumable import** — split a giant dump into importable chunks, pre-check an import, and resume after an interruption.
- **Desensitization** — generate a masked test database (names, emails, phones, IDs) from production data.
- **Schema and data diff** — compare two schemas and emit a sync script, or diff two files/table row by row.
- **AI assistant** — explain a statement, draft SQL, or suggest masking rules. Works with a local Ollama model or an online provider of your choice; nothing is sent unless you configure it.
- **Enterprise extras** — connect to internal databases through an SSH tunnel (no exposed 3306), and keep an audit trail of every write operation, filterable and exportable to CSV.

## What it is not

It is not a general-purpose database administration GUI. Direct connection exists to move data in and out of a file you are working on — if you mainly browse live tables, a dedicated DB client is the better tool. SQL Studio's reason to exist is the 10 GB dump nobody can open.

---

## Editions

| | Personal | Pro | Enterprise |
|---|---|---|---|
| Price | $39 one-time | $89 / year | $599 / year (5 seats) |
| Devices | 1 | 1 | 5 (expandable) |
| Index, browse, edit, bulk edit, export, charset repair, direct DB access | ✓ | ✓ | ✓ |
| Desensitized test DB, schema diff, data diff, sharded export / resumable import, compressed input, AI assistant | — | ✓ | ✓ |
| SSH tunnel, audit trail, invoicing, deployment help | — | — | ✓ |

Prices in CNY on the Chinese site: ¥259 / ¥599 / ¥3999.

**Trial:** 7 days, all Pro features unlocked, starts on first launch. No signup, no card.

**Licensing:** one license per machine, bound to a machine code derived from stable system identifiers only — no MAC address, no removable or virtual device data.

**Moving to another machine:** self-service inside the app (`Settings → About & License → License / Transfer`). On the old machine click *Unbind this machine*; on the new machine enter the purchase email plus the transfer code that was emailed to you. The old license is revoked immediately and the seat count is unchanged. Limit: **2 transfers per rolling 30 days**.

**Refunds:** request from inside the app with a reason. A human reviews it; on approval the machine is unbound, the payment is refunded to the original method, and you get an email. Until approval, your license keeps working.

## Support

- Email: **xuchunjian82@gmail.com**
- Bug reports and feature requests: open an issue in this repository
- Response times: Personal and Pro by email, Enterprise has a direct channel

## Privacy

- Your `.sql` files are read locally and are never uploaded.
- The app contacts `sql.stormyz.cn` for license activation / validation and for update checks.
- AI features call only the endpoint you configure (local Ollama or your own provider key).
- No telemetry, no analytics SDK, no advertising identifier.

---

## Release notes

### 1.7.29
- Trial period extended from 1 day to 7 days.
- SSH tunnel now also authenticates via `keyboard-interactive`, fixing `handshake failed: no supported methods remain` against hardened sshd; error messages now include a Chinese troubleshooting checklist.
- Website: download page gained a first-run guide, SHA-256 display and false-positive notice.

### 1.7.28
- Refund flow changed to request-and-review: submit a reason in the app, a human approves, then the machine is unbound and the refund is issued automatically.
- Admin console gained a refund review pane.

### Earlier
- Large-file indexing cache, statement-type browsing, bulk field edits, CSV export, charset repair, compressed input, sharded export with resume, schema/data diff, desensitization, AI assistant, SSH tunnel, audit trail.
