# Path C — Headless Local CLI Shell Transport (Reference)

> Read this file **only** when taking Path C in `SKILL.md` (neither T3 orchestration nor MCP/ACP workers are available, so you dispatch local coding CLIs in headless background shell processes).

## 1. Verified Local CLI Commands

Probe installed/authenticated CLIs (excluding `SKILL.md` Section 1) and always pass full-permission auto-approve flags:

| CLI | Catalog | Verified Headless Command |
| :--- | :--- | :--- |
| **OpenCode** | `opencode models` | `opencode run -m <provider/model[#variant]> --auto --archived --format json "<prompt>"` |
| **Kilo CLI** | `kilo models` | `kilo run -m <provider/model> --auto [--variant <level>] --format json "<prompt>"` |
| **Mistral Vibe** | `vibe config` | `vibe -p "<prompt>" --model <alias> --auto-approve --trust [--thinking <level>] --output streaming --time-limit 300` |
| **Other CLIs** | `<cli> --help` | Verify headless, auto-approve, model, and reasoning flags from `--help` first |

* **Reasoning Flags**: `opencode` (`-m provider/model#variant`), `kilo` (`--variant <level>`), `vibe` (`--thinking <level>`); omit if unsupported.
* **Free Cap**: Optionally add `--max-price 0` on `vibe` only while free models remain; omit when falling back to paid/untagged IDs.

## 2. Safe Prompt Passing & Background `.log` / `.exit` Monitoring

Write multi-line specs to a temp file outside the repo (`/tmp/co-w<id>.prompt` or `$env:TEMP\co-w<id>.prompt`; pass via `--prompt-file` on `vibe` or read into a variable). Redirect each worker's output to its own `.log` and capture exit code in `.exit`—never spawn external GUI console windows.

### POSIX (bash / zsh)
```bash
(opencode run -m <provider/model> --auto --archived --format json "$(cat /tmp/co-w1.prompt)" > /tmp/co-w1.log 2>&1; echo $? > /tmp/co-w1.exit) &
W1_PID=$!

# Check PID liveness + log heartbeat
ps -p "$W1_PID" >/dev/null 2>&1 && tail -n 10 /tmp/co-w1.log || echo "exited: $(cat /tmp/co-w1.exit 2>/dev/null)"
```

### Windows PowerShell (Built-in Shell Only)
```powershell
$prompt = Get-Content -Raw "$env:TEMP\co-w1.prompt"
$job = Start-Job -ScriptBlock {
  param($dir, $model, $p, $log, $exitFile)
  Set-Location $dir
  opencode run -m $model --auto --archived --format json $p *> $log
  $LASTEXITCODE | Out-File -Encoding ascii $exitFile
} -ArgumentList (Get-Location).Path, '<provider/model>', $prompt, "$env:TEMP\co-w1.log", "$env:TEMP\co-w1.exit"

# Check job state + log heartbeat
Get-Job -Id $job.Id | Select-Object State; Get-Item "$env:TEMP\co-w1.log" -ErrorAction SilentlyContinue | Select-Object Length, LastWriteTime; Get-Content "$env:TEMP\co-w1.log" -Tail 10 -ErrorAction SilentlyContinue
```

## 3. Hard Timeout & Cleanup

* Cap each run at **5–10 min** (`--time-limit` or orchestrator supervision) alongside the 2–3 min deliverable-first idle cut in `SKILL.md` Section 5.
* Remove temporary `co-w*.prompt`, `co-w*.log`, and `co-w*.exit` files once verification finishes.
