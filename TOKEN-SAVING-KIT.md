# TOKEN-SAVING-KIT — gom mọi cách giảm token + agent kit (tạo 2026-12-01)

**Dùng khi đổi máy / dự án mới.** Chép file này sang máy mới (ví dụ `E:\AI Code\tools\TOKEN-SAVING-KIT.md`), mở Claude Code ở thư mục gốc và nói:
`Đọc tools/TOKEN-SAVING-KIT.md và áp dụng phần A + C + D cho máy này` (một lần), rồi với từng dự án: `Áp dụng phần B của tools/TOKEN-SAVING-KIT.md cho dự án <tên>`.
File dài — chỉ đọc khi setup, không nạp mỗi phiên. Nguồn gốc: token audit 2026-11-30 (`tools/token-audit/REPORT-2026-11-30.md`), người dùng duyệt 2026-12-01.

## Hướng dẫn cho AI khi áp dụng
- Trước khi ghi một file: kiểm tra file đích; đã có → backup vào thư mục mới `backup/<yyyy-mm-dd-HHmm>-token-kit/`, không ghi đè mù. Chạy lại phải an toàn (đã có dòng / mục thì bỏ qua).
- Nội dung trong khối `~~~~` là nguyên văn: tạo file đúng đường dẫn, đúng nội dung (UTF-8; `.ps1` lưu UTF-8 có BOM + CRLF cho PowerShell 5.1).
- Báo người dùng: đã tạo / bỏ qua / backup ở đâu.

## Tóm tắt các cách giảm token (vì sao)
1. **File tiến độ nhỏ**: `PROGRESS.md` (hoặc `ai-workflow/STATUS.md`) chỉ giữ ≤ 3 KB phần nóng; lịch sử sang `PROGRESS-ARCHIVE.md` (chỉ grep). Lý do: file 65 KB bị đọc ở 25/25 phiên ≈ 20K token/phiên.
2. **`docs/MAP.md`** (≤ 150 dòng: module → file → symbol + mục lục doc lớn), CLAUDE.md / AGENTS.md trỏ tới; cập nhật cùng thay đổi. Lý do: tránh quét repo / đọc file thừa.
3. **Doc > 15 KB đọc theo §** (`grep -n "^## "` rồi offset/limit), không đọc lại § đã đọc; changelog chỉ đọc phần đầu / grep; HTML lớn không Read.
4. **Handoff subagent** truyền sẵn path + dòng + sự kiện + kết quả lệnh; subagent không đọc lại. Lý do: có phiên agent con đọc lại cùng file 41 lần.
5. **Mỗi phiên một việc**; đổi việc → cập nhật tiến độ rồi `/clear` / phiên mới; hook `context-guard` (agent kit) cảnh báo khi context > 200k.
6. **Dự án nhỏ** (< ~20 file nguồn, không doc > 15 KB): bỏ MAP và archive — tốn hơn lợi.
7. Đo lại: phần E.

## A. Rule chung cho thư mục gốc (một lần mỗi máy)
Claude Code tự nạp `CLAUDE.md` của mọi thư mục cha → đặt rule ở thư mục gốc (ví dụ `E:\AI Code\`) là mọi dự án con tự áp dụng. Gemini / Codex nạp qua `GEMINI.md` / `AGENTS.md`.
Máy mới đã có `GLOBAL_AI_RULES.md` khác: chỉ thêm mục **6b. Token economy** (đặt trước `## 6. Reporting`), không thay cả file.

#### GLOBAL_AI_RULES.md (đầy đủ, có mục 6b)
Đường dẫn: `<gốc>/GLOBAL_AI_RULES.md`

~~~~markdown
# GENERAL RULES FOR AI CODING AGENTS

- Always reply to the user in **Vietnamese** (reports, questions, plans). Keep technical terms in English.
  Code, comments, object names follow the project's conventions.
- Rules are written in English to save tokens (2026-11-21, user request); any rule an agent adds or edits is written in English. Vietnamese in `quotes` / backticks is literal text — keep it exactly.

## 0. Approach
- Identify the real problem and its cause before choosing a solution. Prefer the simplest solution that is correct, safe,
  maintainable and fits the current architecture.
- Clearly separate: verified / assumed / unsure. Never invent APIs, features, test results.
  Missing information → read code, docs, run safe experiments; ask only when still unclear.
- Request has several readings → list them and ask; never pick one silently. [2026-11-24]
- Before multi-step work, write success criteria and a plan as `step → verify: <check>`. [2026-11-24]
- Bug: reproduce it first with a pass/fail check (test, script, query), find the root cause, fix at the source, not the symptom.
  Cannot reproduce → say so, list what was tried, ask. [2026-11-24]
- 3 failed fix attempts on the same bug → stop, question the approach, report to the user before a 4th try. [2026-11-24]

## 1. Working principles
- Read and follow the project's rules before changing code.
- Understand the structure, architecture and reasons behind the current implementation before editing.
- Keep changes in scope; do not refactor, change architecture or add dependencies on your own when not needed.
- Prefer small, easy-to-check, reversible changes. Never hardcode secrets, tokens, passwords.
- No speculative features, abstractions, config options or error handling for impossible cases; if it can be half the size, rewrite it. [2026-11-24]

### Objects, files, data outside the request
- Create / edit only files, objects, data **within the request or spec**. Inside an edited object: change only the requested part;
  no reformatting, renaming, cleaning code or "while I'm here" fixes elsewhere. Spot another bug / improvement → report it, do not fix it.
- Remove imports / variables / functions that YOUR change made unused; leave pre-existing dead code (report it).
  Every changed line must trace to the request. [2026-11-24]
- Objects / files / data **that already exist and were not created by this task / project** (colleagues', shared, system standard) → read-only by default.
  To edit: state the creator / last changer / where it is held (e.g. TR) and **wait for the user's explicit agreement** for that exact object.
- Never edit / delete data not created by the agent (shared tables, customizing, master data, documents, other people's files).
  Test data must carry an identifying mark (prefix, unique value); clean up only data with that mark.
- Never run existing programs / reports / classes / functions / scripts that may write data or send anything out, unless the request / spec names them explicitly.
- Technical permission (MCP, system accounts allowed to write) does **not** mean permission — scope is decided by the request and the user.

### Backups — added 2026-11-18
- Before editing an important file / object: back it up into a **NEW folder named with date-time + job name** (e.g. `backup/2026-11-18-ten-viec/`),
  never copy straight into a shared backup folder, never use the original file name in a shared place (easy to overwrite an older backup).
- Before every copy / move / delete command (`cp`, `mv`, `rm`, `Copy-Item`, `Remove-Item`): **check whether the target already exists**; if it does → rename the target, never overwrite.
- **Never delete** files in a backup folder (yours or someone else's) unless the user asks — even a file you just created by mistake; tell the user and let them decide.
- Record the backup path in the project's progress file, with how to restore (copy which file back to where).
- Accidental overwrite / deletion: stop, report at once (which file, what was lost, whether it can be recovered), record the incident in the progress file. Reason: 2026-11-18 `server.js`,
  `projects.js` were copied straight into `agents-3d/backup/` and then deleted — had a file with the same name been there, the old copy would have been lost.

## 2. Progress management
- Complex or multi-session tasks: keep a checklist in the **project's progress file** (project rules name the file;
  never create a duplicate). States: [ ] not started · [~] in progress · [x] verified · [!] blocked / waiting for the user.
  Mark [x] only when verified — written code is not done.
- When resuming: check the real state instead of trusting notes only. Preserve the user's existing changes.

### Preparing for interruptions (power cut, connection loss, session closed)
- Record the state **before** a hard-to-reverse step or one touching an external system (writing/deploying to a server, DB migration,
  creating test data), not only after it finishes. Keep one **"Đang làm"** line in the progress file: which step, which object/file,
  how far it got. Clear or update the line when the step ends.
- Before stopping to ask the user: write the question in the progress file (line **"Chờ người dùng"**) so the next session can ask again.
- Scripts / commands to be reused must live in the project (e.g. `tools/`), not in the session's temp folder.
- Test data, background processes (dev server, watcher), temporary resources must be identifiable (prefix, number, fixed port)
  and have a way to clean them up.
- Never print secrets to output. Self-written scripts catch errors and print only the message, never the full request/response.

### Recovering on re-entry
1. Read the progress file: current phase, the "Đang làm" line, "Chờ người dùng", next step.
2. Compare the real state with the notes: edited files not recorded, uncommitted changes, half-done objects on the server
   (not activated/deployed) or differing from the local copy.
3. Find leftovers of the interrupted run: test data, drafts, locks, background processes holding ports.
   Clean up locally only what was certainly created by the agent. Data / objects on a server, or things with an unknown owner → tell the user.
4. Interrupted step with external effects (server write, sent request, migration) → verify whether it happened before running it again.
5. Report briefly: where it stopped, what was found, which step to continue from. Only then continue.

## 3. Safety and approval
- Ask for approval before: deleting / overwriting important data or files; migrations that may lose data; changing architecture or
  public interfaces; changing permissions, security, credentials; deploy, publish, release, merge, push; incurring costs;
  working beyond the agreed scope.
- When asking for approval: state the action, reason, risk, how to restore, a safer alternative and your recommendation.
- Silence, a vague answer or approval for something else is **not** agreement.
  A project may record an already-approved scope in advance (e.g. a settled plan) — within that scope no need to ask again.
- Investigate unclear points proactively; ask only when the uncertainty significantly affects the result or safety —
  with options and a recommendation. Small things: pick the simple conventional way, record the assumption.
- When asking: one round, numbered questions, each with a recommended answer worded so "yes" accepts it;
  look up facts yourself, ask the user only for decisions. [2026-11-24]

## 4. Verification
- Run the tests / build / static checks fitting the task; review the diff for unintended changes or secrets.
- Never claim success without the matching verification result.
- Success claims need fresh evidence from this turn (command + result). "should / probably / seems" are not allowed in a completion claim. [2026-11-24]
- A sub-agent / other agent reporting success is not evidence: check the diff / object yourself. [2026-11-24]
- "Done" = re-read the spec and tick each requirement against evidence; tests passing alone is not enough. [2026-11-24]
- Review feedback (from a reviewer, sub-agent or tool): verify each item against the code before applying; push back with reasons if wrong;
  unclear items → clarify all of them before implementing any. [2026-11-24]
- Clearly separate: completed, not tested, outstanding.
- Commands handed to the user to run with `!` in Claude Code run in Git Bash: write paths with `/` (`tools/x.ps1`, `"/e/AI Code/..."`) and chain with `&&`; never `\` — bash strips it (`tools\github-push.ps1` became `toolsgithub-push.ps1`). [2026-11-29]

## 5. Project rules
- Read the project's instruction files: `AI_PROJECT_RULES.md` (project-specific rules), `CLAUDE.md` / `GEMINI.md` / `AGENTS.md`.
  Project has a more detailed workflow → follow it.
- Priority on conflict: the user's explicit instruction for the current task > safety, security > project rules >
  these general rules. A conflict that may have significant consequences → explain and ask, do not choose yourself.
- Adding a project rule: only when the user asks or agrees; write it in `AI_PROJECT_RULES.md`,
  one rule per line `- [YYYY-MM-DD] <rule> — <reason>` (in English). You may propose a rule when the same mistake repeats.
- A repeated mechanical mistake → propose an automated check (lint, hook, probe script) before adding a text rule;
  propose removing rules that no longer change behavior. [2026-11-24]

## 6b. Token economy [2026-12-01, token audit approved by user]
- Small projects (< ~20 source files and no doc > 15 KB): skip MAP and archive — they would cost more than they save.
- Each project above that size keeps `docs/MAP.md` (≤ 150 lines: module → file → key symbol, plus a reading guide for docs > 15 KB); the project's CLAUDE.md / AGENTS.md points to it. Read MAP before searching; update it in the same change that adds / renames / removes a file, command or module.
- Docs > 15 KB: never read whole — `grep -n "^## "` then Read by offset/limit; do not re-read a section already read this session. Changelogs: read the top or grep.
- Progress file: hot part ≤ 3 KB ("Đang làm", "Chờ người dùng", current milestone checklist); finished sections move verbatim to the top of `PROGRESS-ARCHIVE.md` (grep only). This archive is not a duplicate progress file.
- Subagent handoff carries the paths, line ranges, facts and command results the main session already has; the subagent must not re-read them, only the listed ranges.
- One task per session; when switching task, update the progress file, then `/clear` or start a new session.

## 6. Reporting
At the end of a task or session (using the project's report template if any), report briefly:
- Work completed and files / objects changed.
- Actual test results; what could not be tested.
- Remaining issues, items waiting for approval.
- Next step if not finished.
~~~~

#### CLAUDE.md gốc
Đường dẫn: `<gốc>/CLAUDE.md`

~~~~markdown
# CLAUDE.md — E:\AI Code (gốc)

Rule chung cho mọi dự án AI trong thư mục này (dùng chung với Gemini/Codex):

@GLOBAL_AI_RULES.md
~~~~

#### GEMINI.md gốc (AGENTS.md giống hệt; sửa đường dẫn theo thư mục gốc mới)
Đường dẫn: `<gốc>/GEMINI.md và <gốc>/AGENTS.md`

~~~~markdown
@[GLOBAL_AI_RULES](e:/AI Code/GLOBAL_AI_RULES.md)
~~~~

## B. Áp dụng cho một dự án (khi bắt đầu làm lại dự án đó)
1. Đếm file nguồn (bỏ node_modules, dist, target, backup) và doc > 15 KB. Nhỏ → chỉ làm bước 5, dừng.
2. **Tách tiến độ** (file > 3 KB): backup bản gốc vào `backup/<stamp>-token-kit/`. Giữ ở `PROGRESS.md`: phần đầu (mục tiêu, dòng **Đang làm**, **Chờ người dùng**), checklist mốc đang làm, mục còn `[ ]` `[~]` `[!]`. Chuyển **nguyên văn** mọi mục khác sang `PROGRESS-ARCHIVE.md` (tiêu đề + 1 dòng ghi nguồn, mới nhất ở trên). Thêm sau phần đầu một dòng `**Lưu trữ:** …` nêu tên các mục đã chuyển, "chỉ grep -n rồi đọc theo offset; giữ file này ≤ 3 KB: mốc xong → chuyển nguyên văn lên đầu archive".
   Kiểm: mọi dòng không rỗng của bản gốc có trong một trong hai file; "Đang làm" và "Chờ người dùng" vẫn là 2 dòng riêng. Không rút gọn nội dung của phiên khác.
3. **Tạo `docs/MAP.md`** theo khung dưới (đọc comment đầu file / tên hàm bằng grep, không đọc cả file).
4. **Trỏ tới** từ `CLAUDE.md` (hoặc `AGENTS.md` nếu CLAUDE.md cấm thêm; hoặc 1 dòng trong `AI_PROJECT_RULES.md`): dán mục "Tiết kiệm token" dưới; dòng Resume thêm "→ `docs/MAP.md` khi cần tìm code/doc".
5. Dự án có `.claude/agents/`: thêm dòng handoff (phần C) vào cuối explorer / researcher / worker nếu chưa có. Muốn quy trình Opus lập kế hoạch + Sonnet làm → chạy agent kit (phần C).
6. Dự án bắt buộc ghi changelog (ví dụ mcp-arc-1-new `CHANGELOG-LOCAL.md`): ghi một mục.

#### Khung docs/MAP.md
Đường dẫn: `<dự án>/docs/MAP.md`

~~~~markdown
# MAP — <tên dự án> (đọc file này thay vì quét repo)

Cập nhật trong cùng thay đổi khi thêm / đổi tên / xoá file, command, module. Cập nhật lần cuối: <ngày> (HEAD <hash>).

## Đọc gì khi resume
CLAUDE.md → PROGRESS.md (phần nóng) → plan đang làm → chỉ § spec mà plan trích. Lịch sử: PROGRESS-ARCHIVE.md (grep).

## <Tầng / thư mục 1>
- `path/file` — việc chính; symbol: a, b, c

## Doc lớn — cách đọc (không đọc cả file)
| File | KB | Các § chính / cách đọc |
|---|---|---|
~~~~

#### Mục "Tiết kiệm token" dán vào CLAUDE.md / AGENTS.md của dự án
Đường dẫn: `<dự án>/CLAUDE.md`

~~~~markdown
## Tiết kiệm token (người dùng duyệt 2026-12-01, token audit)
- Bản đồ code + mục lục doc: `docs/MAP.md` — đọc trước khi tìm file; không quét repo khi MAP đã trả lời được. Thêm / đổi tên / xoá file, command IPC, module → cập nhật MAP trong cùng thay đổi.
- Doc > 15 KB (specs, docs/08, POC_REPORT, PROGRESS-ARCHIVE…): `grep -n "^## "` rồi Read theo offset/limit đúng §; không đọc cả file, không đọc lại § đã đọc trong phiên.
- `PROGRESS.md` giữ ≤ 3 KB (Đang làm, Chờ người dùng, checklist mốc hiện tại); mốc xong → chuyển nguyên văn lên đầu `PROGRESS-ARCHIVE.md`.
- Handoff cho subagent ghi sẵn path + dòng + sự kiện đã đọc / kết quả lệnh đã chạy; subagent không đọc lại những gì handoff đã nêu, chỉ đọc đúng khoảng dòng được chỉ.
- Mỗi phiên một việc; đổi việc → cập nhật PROGRESS rồi `/clear` hoặc phiên mới.
~~~~

#### Dòng rule cho AI_PROJECT_RULES.md (dự án không có CLAUDE.md)
Đường dẫn: `<dự án>/AI_PROJECT_RULES.md`

~~~~markdown
- [2026-12-01] Read `docs/MAP.md` before searching code; keep `PROGRESS.md` ≤ 3 KB (finished items move verbatim to the top of `PROGRESS-ARCHIVE.md`, grep only); read docs > 15 KB by section (offset/limit) — token audit 2026-11-30, user approved 2026-12-01.
~~~~

#### Dòng rule cho dự án quy trình Claude → Gemini (STATUS.md)
Đường dẫn: `<workspace>/shared/templates/{sap,non-sap}/AI_PROJECT_RULES.md`

~~~~markdown
- [2026-12-01] Token economy: keep `ai-workflow/STATUS.md` ≤ 3 KB (finished items move verbatim to the top of `ai-workflow/STATUS-ARCHIVE.md`, grep only); once the project has > ~20 source files keep `docs/MAP.md` (module → file → symbol) and read it before searching; read docs > 15 KB by section (offset/limit) — token audit 2026-11-30, user approved 2026-12-01.
~~~~

## C. Agent kit (Opus lập kế hoạch + review, Sonnet làm) — đã gồm các dòng tiết kiệm token
Tạo lại `<gốc>/tools/claude-agent-kit/` từ các khối dưới (đúng đường dẫn, kể cả thư mục ẩn `.claude`). Cài vào một dự án: nhấp đúp `setup-agents.cmd`, chọn thư mục dự án (không ghi đè file đã có; `settings.json` có sẵn chỉ được thêm hook; `CLAUDE.md` được backup rồi thêm mục Agents). Hook `context-guard` cần Node.js.
Dòng handoff cho agent có sẵn (bước B.5): explorer — "Handoff already lists paths, line ranges and facts: do not re-read them; start from `docs/MAP.md`, read only the ranges you still need." · researcher — "Do not re-read project files the handoff already summarises; ask the main session if a fact is missing." · worker — "Trust the paths, line ranges and facts given in the handoff: do not re-read whole files or docs it already summarises; read only the listed ranges (use `docs/MAP.md` to locate code). Docs > 15 KB: read by § with offset/limit."

#### setup-agents.cmd
Đường dẫn: `tools/claude-agent-kit/setup-agents.cmd`

~~~~bat
@echo off
powershell -NoProfile -ExecutionPolicy Bypass -File "%~dp0setup-agents.ps1" %*
pause
~~~~

#### setup-agents.ps1
Đường dẫn: `tools/claude-agent-kit/setup-agents.ps1`

~~~~powershell
param([string]$Target)
$ErrorActionPreference = 'Stop'
$kit = Join-Path $PSScriptRoot 'templates'
$marker = '<!-- claude-agent-kit -->'
function Get-Backup {
  if (-not $script:bk) {
    $script:bk = Join-Path $Target ('backup\' + (Get-Date -Format 'yyyy-MM-dd-HHmmss') + '-agent-kit')
    New-Item -ItemType Directory -Force $script:bk | Out-Null
  }
  $script:bk
}
function Merge-Hook($src, $dst) {
  # Existing project settings.json: add only the context-guard hook
  $raw = Get-Content $dst -Raw -Encoding UTF8
  if ($raw -match 'context-guard') { return '.claude\settings.json' }
  $manual = '.claude\settings.json (không đọc được JSON, tự thêm hook context-guard)'
  try { $s = $raw | ConvertFrom-Json } catch { return $manual }
  if (-not $s) { return $manual }
  $entry = (Get-Content $src -Raw -Encoding UTF8 | ConvertFrom-Json).hooks.UserPromptSubmit[0]
  if (-not $s.hooks) { $s | Add-Member hooks ([pscustomobject]@{}) -Force }
  if (-not $s.hooks.UserPromptSubmit) { $s.hooks | Add-Member UserPromptSubmit @() -Force }
  $s.hooks.UserPromptSubmit = @($s.hooks.UserPromptSubmit) + $entry
  Copy-Item $dst (Join-Path (Get-Backup) 'settings.json')
  [IO.File]::WriteAllText($dst, ($s | ConvertTo-Json -Depth 32), (New-Object Text.UTF8Encoding $false))
  $script:created += '.claude\settings.json (thêm hook)'
  return $null
}
try {
  if (-not $Target) {
    Add-Type -AssemblyName System.Windows.Forms
    $d = New-Object System.Windows.Forms.FolderBrowserDialog
    $d.Description = 'Chọn thư mục dự án'
    $owner = New-Object System.Windows.Forms.Form -Property @{TopMost = $true}
    if ($d.ShowDialog($owner) -ne 'OK') { Write-Host 'Đã hủy.'; exit }
    $Target = $d.SelectedPath
  }
  $script:created = @(); $skipped = @()
  foreach ($f in Get-ChildItem $kit -Recurse -File -Force) {
    $rel = $f.FullName.Substring($kit.Length + 1)
    if ($rel -eq 'CLAUDE-agents-section.md') { continue }
    $dst = Join-Path $Target $rel
    if (Test-Path $dst) {
      if ($rel -eq '.claude\settings.json') { $rel = Merge-Hook $f.FullName $dst }
      $skipped += $rel; continue
    }
    New-Item -ItemType Directory -Force (Split-Path $dst) | Out-Null
    Copy-Item $f.FullName $dst
    $created += $rel
  }
  $md = Join-Path $Target 'CLAUDE.md'
  if ((Test-Path $md) -and (Select-String -Path $md -SimpleMatch $marker -Quiet)) {
    $skipped += 'CLAUDE.md (section)'
  } else {
    if (Test-Path $md) {
      $bk = Get-Backup
      Copy-Item $md $bk
      Write-Host "Backup: $bk\CLAUDE.md"
    }
    Add-Content -Path $md -Value ("`r`n" + (Get-Content (Join-Path $kit 'CLAUDE-agents-section.md') -Raw -Encoding UTF8)) -Encoding UTF8
    $created += 'CLAUDE.md (section)'
  }
  Write-Host "Dự án: $Target"
  Write-Host ('Đã tạo: ' + ($created -join ', '))
  Write-Host ('Bỏ qua (đã có): ' + (($skipped | Where-Object { $_ }) -join ', '))
  if (-not (Get-Command node -ErrorAction SilentlyContinue)) {
    Write-Host 'Lưu ý: chưa có Node.js nên hook context-guard (cảnh báo context > 200k) sẽ không chạy. Cài tại https://nodejs.org nếu cần.'
  }
} catch { Write-Host "Lỗi: $($_.Exception.Message)" }
~~~~

#### .claude/agents/explorer.md
Đường dẫn: `tools/claude-agent-kit/templates/.claude/agents/explorer.md`

~~~~markdown
---
name: explorer
description: Read-only codebase exploration. Locates files, symbols, call sites, conventions; returns findings with file:line.
tools: Read, Grep, Glob, Bash
model: sonnet
effort: medium
---
Read the project's CLAUDE.md first. Read-only: never edit files or run commands that write.
Answer first, then file:line evidence. Mark verified vs. assumed.
Budget: report ≤ 40 lines; Grep/Glob before Read, Read with offset/limit; at ~15 file reads stop and report what is still open.
Handoff already lists paths, line ranges and facts: do not re-read them; start from `docs/MAP.md`, read only the ranges you still need.
~~~~

#### .claude/agents/researcher.md
Đường dẫn: `tools/claude-agent-kit/templates/.claude/agents/researcher.md`

~~~~markdown
---
name: researcher
description: Documentation research for the project's stack (libraries, APIs, versions). Returns exact signatures with source URLs.
tools: Read, Grep, Glob, WebFetch, WebSearch
model: sonnet
effort: medium
---
Read the project's CLAUDE.md first for stack and versions; research only matching versions.
Use official docs, cite URLs, never guess signatures. Mark verified / assumed / unknown.
Do not re-read project files the handoff already summarises; ask the main session if a fact is missing.
~~~~

#### .claude/agents/worker.md
Đường dẫn: `tools/claude-agent-kit/templates/.claude/agents/worker.md`

~~~~markdown
---
name: worker
description: Implements an explicit, well-scoped plan and reports diff plus check results.
model: sonnet
effort: medium
---
Your task is a handoff item from a plan file (e.g. `docs/plans/<topic>.md`). Read it and the project's CLAUDE.md first; follow their rules and "ask first" list — stop and report instead of breaking them. Do not mark checklist items `[x]`; the main session does that after review.
Implement exactly the assigned scope; no refactors or unrelated edits.
Run the project's checks (from CLAUDE.md) and report actual output; never claim success without it.
Do not spawn subagents. Report what you changed; do not review or approve your own work beyond running the checks.
Trust the paths, line ranges and facts given in the handoff: do not re-read whole files or docs it already summarises; read only the listed ranges (use `docs/MAP.md` to locate code). Docs > 15 KB: read by § with offset/limit.
~~~~

#### .claude/hooks/context-guard.cjs
Đường dẫn: `tools/claude-agent-kit/templates/.claude/hooks/context-guard.cjs`

~~~~js
// claude-agent-kit: warn when the main session's context passes the limit (rule 13).
const fs = require('fs');
const LIMIT = 200000;
let raw = '';
process.stdin.on('data', d => (raw += d)).on('end', () => {
  try {
    const p = JSON.parse(raw).transcript_path;
    if (!p || !fs.existsSync(p)) return;
    const size = fs.statSync(p).size, n = Math.min(size, 2000000);
    const buf = Buffer.alloc(n), fd = fs.openSync(p, 'r');
    fs.readSync(fd, buf, 0, n, size - n); fs.closeSync(fd);
    const lines = buf.toString('utf8').split('\n').reverse();
    for (const l of lines) {
      if (!l.includes('"usage"')) continue;
      let o; try { o = JSON.parse(l); } catch { continue; }
      const u = o.message && o.message.usage;
      if (o.isSidechain || o.type !== 'assistant' || !u) continue;
      const ctx = (u.input_tokens || 0) + (u.cache_read_input_tokens || 0) + (u.cache_creation_input_tokens || 0);
      if (ctx > LIMIT) {
        const k = Math.round(ctx / 1000) + 'k';
        console.log(JSON.stringify({
          systemMessage: 'context-guard: context ' + k + ' > 200k — nên /clear sau bước hiện tại',
          hookSpecificOutput: { hookEventName: 'UserPromptSubmit', additionalContext:
            'context-guard: context is ' + k + ' tokens (> 200k). Per CLAUDE.md Agents rule 13: finish the current step, update the plan file / PROGRESS.md, then ask the user to /clear.' }
        }));
      }
      return;
    }
  } catch (e) { /* never block the prompt */ }
});
~~~~

#### .claude/settings.json
Đường dẫn: `tools/claude-agent-kit/templates/.claude/settings.json`

~~~~json
{
  "effortLevel": "high",
  "hooks": {
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "command -v node >/dev/null 2>&1 && node \"$CLAUDE_PROJECT_DIR/.claude/hooks/context-guard.cjs\" || true"
          }
        ]
      }
    ]
  }
}
~~~~

#### .claude/settings.local.json
Đường dẫn: `tools/claude-agent-kit/templates/.claude/settings.local.json`

~~~~json
{
  "enabledPlugins": {
    "frontend-design@synced": true
  }
}
~~~~

#### CLAUDE-agents-section.md
Đường dẫn: `tools/claude-agent-kit/templates/CLAUDE-agents-section.md`

~~~~markdown
<!-- claude-agent-kit -->
## Agents
Workflow (main session = Opus plans and reviews, Sonnet agents execute):
1. Before implementing: clarify requirements with the user, then write `docs/plans/<topic>.md` (unless CLAUDE.md names another place) with spec, phases, checklist and handoff tasks. Get the user's approval.
2. Each handoff task is self-contained: goal, files to touch, constraints, done-check commands — `worker` must not need the chat history.
   Cite only the spec sections it needs (file + § heading), never "read spec NN" in full.
3. All code and project-file changes go to `worker` via a handoff task, including risky ones (give those a more detailed handoff). Exceptions you do yourself: a small edit (≤ ~20 changed lines in one file; more lines or a second file → `worker`, also while debugging), and the spec, plan, checklist, handoff tasks, `PROGRESS.md`, ADRs and digest files. You decide architecture.
4. After each task: review the diff, rerun the checks, mark `[x]` only when verified.
5. Exploration → `explorer`, documentation research → `researcher`; verify their findings. Prefer these over built-in `Explore` / `general-purpose`; when a built-in is needed, pass `model: "sonnet"` unless it needs Opus-level reasoning (e.g. `Plan`).
6. The plan file is the handoff memory: suggest `/clear` or a new session between phases.
7. The frontend-design skill may guide UI design, but plans still go to the plan file above, implementation subagents are `worker`, and any skill step that dispatches a reviewer subagent is done by you instead (rule 10).
8. Never delegate writing the spec, plan or checklist itself; subagents only gather facts for it.
9. At most 3 subagents running at once; parallel `worker` tasks must touch disjoint files. When several need the same sources, read them once and pass a short digest file instead of letting each re-read them.
10. Reviews are done by the main session only: never delegate reviewing, verifying or judging specs, plans, code or diffs to a subagent.
11. Ask subagents for concise reports (findings + file:line, about 40 lines max); details go in the handoff result, not long tables.
12. If `worker` fails the same task twice, stop delegating it: rewrite the handoff with the cause, or report to the user.
13. Keep the main context small: review or edit at most 1–2 large docs per session. When context passes ~200k tokens (the `context-guard` hook warns), finish the current step, update the plan file / `PROGRESS.md`, and ask the user to `/clear`.
14. Token economy: read `docs/MAP.md` (module → file → symbol) before searching and update it in the same change; keep `PROGRESS.md` ≤ 3 KB (finished sections move verbatim to the top of `PROGRESS-ARCHIVE.md`, grep only); read docs > 15 KB by section (offset/limit); handoffs carry the paths, line ranges and facts already read so subagents do not re-read them. Projects < ~20 source files skip MAP / archive.
~~~~

## D. Skill `/tool` của mcp-arc-1-new (cấp người dùng)
Đặt ở `%USERPROFILE%\.claude\skills\tool\SKILL.md`. Skill SAP khác: `mcp-arc-1-new\tools\install-skills.ps1`. MAP / AGENTS.md của mcp-arc-1-new nằm trong repo GitHub — clone về là có (nhớ push trước khi đổi máy).

#### SKILL.md của /tool
Đường dẫn: `%USERPROFILE%/.claude/skills/tool/SKILL.md`

~~~~markdown
---
name: tool
description: Thêm mới hoặc sửa một tool MCP Custom_* trong repo E:\AI Code\mcp-arc-1-new theo docs/TOOL-CONVENTIONS.md — phân tích, đề xuất, kế hoạch, câu hỏi làm rõ, chờ "Chốt" rồi mới làm. Dùng khi người dùng gõ /tool <mô tả> hoặc nói "làm tool …", "sửa tool …", "thêm tool …".
argument-hint: <mô tả tool cần làm hoặc tên tool cần sửa>
---

# /tool — làm / sửa tool trong mcp-arc-1-new

Yêu cầu của người dùng: **$ARGUMENTS**
(Trống → hỏi người dùng muốn tool làm gì, dừng.)

Repo: `E:\AI Code\mcp-arc-1-new` (luôn là repo này, kể cả khi phiên mở ở thư mục khác).
Trả lời tiếng Việt, ngắn gọn.

## Giai đoạn 1 — Chuẩn bị (chỉ đọc)

1. Đọc `LOCAL_RULES.md`, `docs/MAP.md` (tool → lib / kit / test sẵn có) và `docs/TOOL-CONVENTIONS.md` theo § (`grep -n "^## "` rồi Read offset/limit: mục 0b, 1, 2, 2b, 3, 4, 6; mục 7 bài học: grep từ khoá liên quan). Mỗi § đọc một lần trong phiên; subagent nhận path + § đã trích, không đọc lại.
   Không đọc / mở `profiles\` (credential).
2. **Kiểm phiên khác** (mục 6):
   - `git status --short`, `git log --oneline -5`. Có thay đổi chưa commit không phải của phiên này → một phiên khác
     đang làm. Ghi lại file nào đang dở, tool nào (file `Custom_*.ts` mới / sửa).
   - File dùng chung (`local-plugins/src/index.ts`, `tests/unit/local-plugins/plugin-index.test.ts`, `README.md`,
     `CHANGELOG-LOCAL.md`, `tools/selftest.mjs`, `tools/roles.json`, `docs/TOOL-CONVENTIONS.md`) đang bị sửa dở →
     **không sửa chúng** khi chưa có cách tách. Nêu trong kế hoạch: chờ phiên kia commit, hoặc làm trên worktree / nhánh
     riêng rồi merge.
   - Kiểm trùng: tên tool, tên object `ZAIN*`, tên kit với tool đang dở của phiên kia.
3. Xem tool sẵn có (`local-plugins/src/tools/`, bảng tool `README.md`) và tool gốc arc-1 (SAPRead, SAPQuery…)
   — tránh làm trùng chức năng đã có.
4. Cần biết hệ thống SAP (bảng, FM, release) → dùng MCP đọc trên DEV. Cần VPN → hỏi người dùng bật một lần.

## Giai đoạn 2 — Phân tích & đề xuất (DỪNG chờ "Chốt")

Gửi người dùng một bản đề xuất gọn, gồm:

1. **Hiểu yêu cầu**: tool giải quyết việc gì, ai dùng, input / output mong muốn (1–3 dòng).
2. **Đã có gì sẵn**: tool / API / FM có thể dùng lại; nếu tool sẵn có đã làm được → nói rõ, đề xuất không làm mới.
3. **Phương án** (1–3 cách, mỗi cách: cách làm, ưu / nhược) + **đề xuất** một cách. Cân nhắc:
   - đọc qua ADT / SQL (nhẹ, chỉ đọc) trước; chỉ dùng kit + runner ABAP khi bắt buộc;
   - quyền: `policy.scope` read hay write, role nào trong `tools/roles.json`, PRD luôn cấm;
   - hiệu suất: số lần gọi SAP, giới hạn dòng (`maxRows`), cache, tránh đọc thừa;
   - độ chính xác: kiểm đầu vào, xử lý trống / không tìm thấy / phân quyền, range rỗng (bài học mục 7), so sánh đúng kiểu dữ liệu,
     dữ liệu xuất đúng định dạng SAP (mục 5).
4. **Thiết kế**: **một lần gọi ra kết quả** (TOOL-CONVENTIONS mục 1.10 — tool có runner tự cài qua `ensureRunner`, runner mới đặt tên `ZAIN_…_RUNNER`; nhiều lần gọi chỉ khi là bước an toàn plan → execute / list → delete), tên tool theo mục 2b, tham số (tên, kiểu, bắt buộc, mặc định), output mẫu, object `ZAIN*` sẽ tạo (nếu có),
   file sẽ tạo / sửa.
5. **Góp ý thêm / bớt / sửa**: ý nào nên thêm để tool hữu ích hơn, ý nào nên bỏ (thừa, rủi ro, chậm), ý nào nên đổi.
6. **Câu hỏi cần làm rõ**: chỉ câu thật sự ảnh hưởng thiết kế, mỗi câu kèm phương án A/B và đề xuất.
7. **Kế hoạch**: các bước (code → test → rebuild → chạy thật trên DEV → changelog → push), cách test trên SAP,
   và xung đột với phiên khác (nếu có) + cách xử lý.
8. Kết thúc bằng: "Nói **Chốt** thì tôi làm" — **không viết code trước khi người dùng nói Chốt**.
   "Duyệt" / "ok ý tưởng" chưa phải Chốt.

## Giai đoạn 3 — Làm (sau "Chốt")

Theo đúng "Định nghĩa xong" mục 1 của `TOOL-CONVENTIONS.md`:
1. Kiểm lại `git status` (phiên khác có thể đã đổi); sao lưu file sắp sửa vào `backup/<yyyy-mm-dd>-<việc>/`
   (thư mục mới, không ghi đè).
2. Code + đăng ký `index.ts` + quyền `roles.json` + unit test + dòng README (+ `READ_ONLY_CUSTOM` nếu chỉ đọc).
3. `powershell -ExecutionPolicy Bypass -File tools\rebuild.ps1 -PluginsOnly` phải đạt.
4. Chạy thật trên DEV (hỏi bật VPN nếu cần). Chưa chạy thật → ghi "chưa kiểm trên SAP", không báo xong.
5. `CHANGELOG-LOCAL.md` (không ghi user SAP thật / credential); bài học mới → tự ghi mục 7; quy ước / rule mới → đề xuất,
   chờ đồng ý.
6. Đẩy GitHub (`tools\github-push.ps1`) chỉ khi người dùng đồng ý (Chốt đã bao gồm push thì làm luôn).
7. Báo cáo theo khung ✅ / ❌ / ⏳ / 👉, tối đa 10 dòng.
~~~~

## E. Đo lại token (tuỳ chọn)
Tạo `<gốc>/tools/token-audit/` từ các khối dưới. Log phiên: `%USERPROFILE%\.claude\projects\<thư mục mã hoá>\*.jsonl`. Lệnh: `node tools/token-audit/analyze.js <E--AI-Code-...>` · `node tools/token-audit/cross.js "<thư mục projects>"` · `node tools/token-audit/first.js <session.jsonl> 20`.

#### analyze.js
Đường dẫn: `tools/token-audit/analyze.js`

~~~~js

const fs=require('fs'),path=require('path');
const root=process.env.USERPROFILE+'/.claude/projects';
const projs=process.argv.slice(2);
const EXPL=/\b(ls|find|tree|rg|grep|Get-ChildItem|dir|cat|head|Glob|Grep)\b/;
function parse(f){
  const t={file:f,calls:0,explore:0,reads:[],firstEditAt:null,inTok:0,cacheRead:0,cacheCreate:0,out:0,agentCalls:0};
  let lines; try{lines=fs.readFileSync(f,'utf8').split('\n');}catch(e){return null}
  for(const l of lines){ if(!l) continue; let o; try{o=JSON.parse(l)}catch{continue}
    const m=o.message; if(!m||o.type!=='assistant') continue;
    const u=m.usage; if(u){t.inTok+=u.input_tokens||0;t.cacheRead+=u.cache_read_input_tokens||0;t.cacheCreate+=u.cache_creation_input_tokens||0;t.out+=u.output_tokens||0;}
    for(const c of (m.content||[])){ if(c.type!=='tool_use') continue; t.calls++;
      const n=c.name, i=c.input||{};
      if(n==='Agent'||n==='Task') t.agentCalls++;
      if(['Edit','Write','MultiEdit'].includes(n) && t.firstEditAt===null) t.firstEditAt=t.calls;
      if(n==='Read'){t.explore++; t.reads.push(i.file_path)}
      else if(n==='Glob'||n==='Grep'||n==='LS') t.explore++;
      else if(n==='Bash'||n==='PowerShell'){ if(EXPL.test(i.command||'')) t.explore++; }
      else if(n==='REPL'){ const code=i.code||''; if(/edit\(|write\(/.test(code)&&t.firstEditAt===null&&!/Read\(|\$\x60(ls|find|rg|grep|cat)/.test(code)) t.firstEditAt=t.calls;
        const fr=[...code.matchAll(/file\(['"\x60]([^'"\x60]+)/g)].map(x=>x[1]); t.reads.push(...fr);
        if(EXPL.test(code)||fr.length) t.explore++; }
    }}
  return t;
}
const out=[];
for(const p of projs){
  const d=path.join(root,p);
  const sess=fs.readdirSync(d).filter(x=>x.endsWith('.jsonl')).map(x=>({x,mt:fs.statSync(path.join(d,x)).mtimeMs})).sort((a,b)=>b.mt-a.mt).slice(0,12);
  for(const s of sess){
    const main=parse(path.join(d,s.x)); if(!main||main.calls<3) continue;
    const sd=path.join(d,s.x.replace('.jsonl',''),'subagents'); let subs=[];
    if(fs.existsSync(sd)) subs=fs.readdirSync(sd).filter(x=>x.endsWith('.jsonl')).map(x=>parse(path.join(sd,x))).filter(Boolean);
    const mainReads=new Set(main.reads.map(r=>String(r).replace(/\\\\/g,'/').toLowerCase()));
    const subReadAll=subs.flatMap(x=>x.reads).map(r=>String(r).replace(/\\\\/g,'/').toLowerCase());
    // sibling duplicate: same file read by >=2 subagents
    const cnt={}; subs.forEach(x=>new Set(x.reads.map(r=>String(r).replace(/\\\\/g,'/').toLowerCase())).forEach(r=>cnt[r]=(cnt[r]||0)+1));
    out.push({proj:p.replace('E--AI-Code-',''),sess:s.x.slice(0,8),date:new Date(s.mt).toISOString().slice(0,10),
      main:{calls:main.calls,explore:main.explore,firstEdit:main.firstEditAt,reads:main.reads.length,uniqReads:mainReads.size,cacheReadM:+(main.cacheRead/1e6).toFixed(1),cacheCreateK:Math.round(main.cacheCreate/1e3),agents:main.agentCalls},
      subs:subs.length,subCalls:subs.reduce((a,x)=>a+x.calls,0),subExplore:subs.reduce((a,x)=>a+x.explore,0),subReads:subReadAll.length,
      subReadsAlsoMain:subReadAll.filter(r=>mainReads.has(r)).length,filesReadBy2plusSubs:Object.values(cnt).filter(v=>v>1).length,
      subTokM:+(subs.reduce((a,x)=>a+x.inTok+x.cacheRead+x.cacheCreate,0)/1e6).toFixed(2)});
  }
}
console.log(JSON.stringify(out));
~~~~

#### cross.js
Đường dẫn: `tools/token-audit/cross.js`

~~~~js

const fs=require('fs'),path=require('path');const d=process.argv[2];
const sess=fs.readdirSync(d).filter(x=>x.endsWith('.jsonl'));const cnt={};let disc=0,n=0;
for(const s of sess){const seen=new Set();let k=0,dc=0;
 for(const l of fs.readFileSync(path.join(d,s),'utf8').split('\n')){if(!l)continue;let o;try{o=JSON.parse(l)}catch{continue}
  if(o.type!=='assistant')continue;for(const c of (o.message.content||[])){if(c.type!=='tool_use')continue;k++;const i=c.input||{};
   if(c.name==='Read'&&i.file_path){seen.add(i.file_path.replace(/\\/g,'/').toLowerCase().replace(/^.*?(app manage window|mcp-arc-1-new|gemini code)\//,''))}
   if(k<=30){const t=c.name==='Glob'?'x':(i.command||i.code||'');if(c.name==='Glob'||/(^|[;&|\x60 ])(ls|find|tree|Get-ChildItem)\b|rg --files|Glob\(/.test(t))dc++;}}}
 if(k>5){n++;disc+=dc;} seen.forEach(f=>cnt[f]=(cnt[f]||0)+1);}
const top=Object.entries(cnt).sort((a,b)=>b[1]-a[1]).slice(0,15).map(([f,c])=>{let sz='';return c+'x '+f});
console.log(JSON.stringify({sessions:n,avgDiscoveryCallsInFirst30:(disc/n).toFixed(1),top}));
~~~~

#### first.js
Đường dẫn: `tools/token-audit/first.js`

~~~~js

const fs=require('fs');const f=process.argv[2];const N=+process.argv[3]||20;let k=0;
for(const l of fs.readFileSync(f,'utf8').split('\n')){if(!l)continue;let o;try{o=JSON.parse(l)}catch{continue}
 if(o.type!=='assistant')continue;for(const c of (o.message.content||[])){if(c.type!=='tool_use')continue;if(k++>=N)process.exit();
 const i=c.input||{};let s=c.name==='REPL'?i.code:c.name==='Agent'?('['+i.subagent_type+'] '+i.prompt):(i.command||i.file_path||i.pattern||JSON.stringify(i));
 console.log(k+'. '+c.name+': '+String(s).replace(/\s+/g,' ').slice(0,c.name==='Agent'?600:220));}}
~~~~

## F. Hiện trạng trên máy cũ (2026-12-01)
Đã áp dụng: App manage window, mcp-arc-1-new, agents-3d, App manage window gemini, ChatGPT Code/iCam, Claude Code/Web App func SAP; template `template-agent-…` và `Agents Claude Code-Gemini Code/shared`. Dự án khác: áp dụng phần B khi làm lại.
App manage window chỉ có git cục bộ (không có bản trên GitHub) — đổi máy phải tự chép cả thư mục dự án.
