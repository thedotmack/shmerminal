# Plan: Wire Shmerminal CLI Happy Path

**Goal**: `shmerm run -- bash` starts a durable detached session, prints a phone-friendly URL, the URL serves a working terminal viewer with three tabs (Watch/Type/Message agent), and messages sent from the web land in the agent's inbox. Sub-commands `list`, `attach`, `send`, `tail`, `wait-idle`, `inbox`, `reply`, `kill`, `status`, `urls` all work.

## Current State

- `src/shmerm.ts` — single-session foreground wrapper. Has the PTY + HTTP + WS + tunnel orchestration, but it dies when its parent dies. Imports inbox helpers from `sessions.ts`.
- `src/sessions.ts` — has `runHost()` (PTY + unix control socket + inbox), `startSession()` (re-execs `node sessions.js __host__ <id> <cmd> <args...>` detached), client primitives (`call`, `listSessions`, `send`, `tail`, `kill`, `waitIdle`, `readInbox`, `replyInbox`). **Missing**: HTTP/WS server inside `runHost`, tunnel start, port persisted into meta.json.
- `src/tunnel.ts` — solid. Don't touch.
- `src/shmerm_agent.py` — agent adapter. Out of scope for this PR.
- `package.json` declares bin `shmerm → dist/cli.js`. **`cli.ts` doesn't exist.**
- node_modules not installed.

## Constraints (from CLAUDE.md)

- TypeScript strict, ESM, `tsc → dist/`.
- No new deps. Only `node-pty` and `ws`.
- One detached host per session. State at `~/.shmerminal/sessions/<id>/`.
- stderr for human output. stdout untouched in PTY passthrough; JSON to stdout when `--json`.
- Token-gated URLs. Random per-session token in path.
- Three input channels in web UI as tabs: Watch, Type, Message agent.
- `wait-idle` is load-bearing.
- Fail loudly. Don't silently overwrite state.

---

## Phase 0 — Bootstrap

**What to do**:
1. `npm install` to populate `node_modules` so `tsc` and `node-pty` work.
2. Run `npm run typecheck` to capture the current baseline of errors before changes (expect failures from missing `cli.ts` reference being absent — but the code as-is should typecheck since `cli.ts` is just declared in `bin`).

**Verification**:
- `node_modules/` populated.
- Baseline `tsc --noEmit` output captured (paste into commit notes if anything fails before our changes).

**Anti-pattern guards**:
- Don't add deps. If `node-pty` rebuild fails, that's a known issue; report it, don't paper over with ts-ignore.

---

## Phase 1 — Move HTTP/WS server into `runHost`

**What to implement**: The HTTP/WS server currently in `shmerm.ts` (lines 68–339, the `PAGE`/server/wss block) belongs in `sessions.ts:runHost`. The detached host should serve the web UI itself — the wrapper just prints the URL and exits.

**Concrete changes**:

In `src/sessions.ts:runHost(id, cmd, args)`:

1. After `await writeMeta(meta)` and the term wiring, **add** an HTTP server bound to `127.0.0.1:0` (ephemeral port) plus a `WebSocketServer({ noServer: true })`. Pattern: copy from `src/shmerm.ts:254-302`.
2. The `PAGE()` HTML factory (`src/shmerm.ts:79-252`) moves to a top-level helper in `sessions.ts` (or a new `src/web.ts` if it gets ugly — prefer inlining for now to avoid sprawl).
3. Routes use `meta.token`:
   - `GET /view/<token>` → `PAGE()`
   - `POST /kill/<token>` → `term.kill()` then 200
   - `GET /kill/<token>` → tiny confirm form
   - `WS /stream/<token>` → upgrade
4. WS handler: on connect, send the scrollback tail (use `readTail(id, 4096)` — already exists). Broadcast PTY data to clients on `term.onData`. Handle messages:
   - `{t:"i",d}` → `term.write(d)` (suppress if read-only mode in future; for now allow)
   - `{t:"r",cols,rows}` → `term.resize`
   - `{t:"k"}` → `term.kill()`
   - `{t:"inbox_sync"}` → reply with `{t:"inbox", msgs: await inboxList(id)}`
   - `{t:"inbox_send", text}` → `inboxAppend(id, {text, source:"web"})`, then broadcast `{t:"inbox_one", msg}` to all WS clients **and** notify any inbox subscribers via internal `inboxSubs` flush logic (the existing `inbox_notify_new` socket op should be invoked in-process — easiest path: call a local `notifyInboxSubsOfNew()` helper that does the same work as the `inbox_notify_new` case).
5. After `server.listen(0)` resolves, write the assigned port into `meta.port` and re-persist via `writeMeta(meta)`.
6. On `term.onExit`, close the HTTP server and tunnel before `process.exit(0)`.

**Tunnel integration** (inside runHost):
- If env `SHMERM_TUNNEL=1` is set when host re-execs, call `startTunnel(meta.port)`. On success, write `meta.public_url = tunnel.url` and re-persist meta.
- Tunnel close on exit.

**Documentation references**:
- `src/shmerm.ts:79-252` — full `PAGE` HTML+JS, ready to copy.
- `src/shmerm.ts:254-302` — HTTP/WS server skeleton.
- `src/tunnel.ts:103-112` — `startTunnel(port)` signature.
- `src/sessions.ts:67-105` — inbox helpers already imported.
- `src/sessions.ts:155-237` — existing unix socket protocol; **do not duplicate** these handlers in the WS path; the WS path is a separate channel for browsers, the unix socket is for the CLI.

**Verification checklist**:
- `npm run build` passes.
- Manual: `node -e "require('./dist/sessions.js').runHost('test', 'bash', [])"` (or just rely on `shmerm run` once the CLI is wired in Phase 2).
- `cat ~/.shmerminal/sessions/test/meta.json` shows non-zero `port`.
- `curl http://127.0.0.1:<port>/view/<token>` returns HTML containing `xterm`.

**Anti-pattern guards**:
- Don't bind to `0.0.0.0`. Bind to `127.0.0.1` for localhost; LAN access happens via the printed LAN-IP URL (compute LAN IP once in `runHost`, write it into a meta field if you want — but not required for happy path; the `urls` command can compute it lazily).
- Don't duplicate inbox state in memory. The JSON file is the source of truth. Always read via `inboxList`, mutate via `inboxAppend`/`inboxMarkDelivered`/`inboxAddReply`.
- Don't import `notifyDelivered`/`notifyReply` from the old `shmerm.ts`. Those go away in Phase 3.

---

## Phase 2 — Create `src/cli.ts`

**What to implement**: Single dispatcher routing `shmerm <subcommand>` to functions already in `sessions.ts`. No framework. Hand-roll `process.argv` parsing — small surface.

**Subcommands** (mirror CLAUDE.md's enumerated list):

| Subcommand | Behavior |
|---|---|
| `run [--tunnel] [--json] -- <cmd> [args...]` | `startSession(cmd, args)` (passing `SHMERM_TUNNEL=1` env if `--tunnel`), wait for meta to gain a non-zero port (poll meta.json up to 5s), print URLs to stderr; print `{id, port, token, view_url, kill_url, public_url?}` to stdout if `--json`. |
| `list [--json]` | `listSessions()` → table on stderr or JSON on stdout. Columns: id, status, cmd, started, idle. |
| `attach <id>` | Open unix socket, `op: "attach"`, pipe frames to stdout (`type: "out"` → write `data`), set raw stdin and pipe to `op: "input"`. Resize on stdout resize → `op: "resize"`. Detach on `Ctrl-]` (or just on SIGINT — keep it simple; document `Ctrl-C` is forwarded to PTY, use SIGQUIT to detach? — pick one: SIGINT detaches the wrapper, sends nothing to PTY by default, while `Ctrl-]` sequence is forwarded. **Decision**: detach on receiving the byte `0x1d` (Ctrl-]), forward all others. Print "[detached]" to stderr on detach.) |
| `send <id> <text>` | `send(id, text)`. Append `\r` if user passes `--enter`. |
| `tail <id> [--lines N]` | Print last N lines of scrollback to stdout. |
| `wait-idle <id> [--quiet-ms N] [--timeout-ms N]` | `waitIdle(id, quiet, timeout)` and print result; non-zero exit on `timeout: true`. |
| `inbox <id> [--json] [--watch]` | Default: `readInbox(id)` and print pending msgs. `--watch`: open unix socket with `op: "inbox_watch"`, stream incoming frames forever. |
| `reply <id> <msg_id> <text>` | `replyInbox(id, msgId, text)`. |
| `kill <id>` | `kill(id)`. |
| `status <id> [--json]` | Read meta.json. Print human or JSON. |
| `urls <id>` | Print view URL, kill URL, public URL (if any). Compute LAN IP locally. |

**Documentation references**:
- `src/sessions.ts:268-318` — every primitive needed (`startSession`, `call`, `listSessions`, `send`, `tail`, `kill`, `waitIdle`, `readInbox`, `replyInbox`).
- `src/sessions.ts:282-301` — `call(id, op, expectFrames)` for any custom op.
- `src/shmerm.ts:311-316` — LAN IP helper. Move it into `cli.ts` (or into `sessions.ts` and export). Prefer `sessions.ts` exporting `lanIp()`.

**Skeleton** (write this verbatim shape):
```ts
// src/cli.ts
import { startSession, listSessions, send as sendInput, tail, kill,
         waitIdle, readInbox, replyInbox, call, lanIp } from "./sessions.js";
import fs from "node:fs/promises";
import path from "node:path"; import os from "node:os";

const argv = process.argv.slice(2);
const sub = argv[0];
const rest = argv.slice(1);

async function main() {
  switch (sub) {
    case "run":      return cmdRun(rest);
    case "list":     return cmdList(rest);
    case "attach":   return cmdAttach(rest);
    case "send":     return cmdSend(rest);
    case "tail":     return cmdTail(rest);
    case "wait-idle":return cmdWaitIdle(rest);
    case "inbox":    return cmdInbox(rest);
    case "reply":    return cmdReply(rest);
    case "kill":     return cmdKill(rest);
    case "status":   return cmdStatus(rest);
    case "urls":     return cmdUrls(rest);
    case "-h": case "--help": case "help": case undefined: return printHelp();
    default: process.stderr.write(`unknown subcommand: ${sub}\n`); printHelp(); process.exit(2);
  }
}
main().catch(e => { process.stderr.write(`error: ${e?.message ?? e}\n`); process.exit(1); });
```

**Verification checklist**:
- `npm run build` succeeds.
- `node dist/cli.js help` prints usage.
- `node dist/cli.js run -- bash` prints a `view` URL on stderr and detaches.
- `node dist/cli.js list` shows the new session.
- `curl http://127.0.0.1:<port>/view/<token>` serves HTML.
- `node dist/cli.js inbox <id>` prints `[]` (empty).
- POST a message via the web (or via `node dist/cli.js call ...`) and `node dist/cli.js inbox <id>` returns it once.
- Subsequent `inbox <id>` returns `[]` (delivered).
- `node dist/cli.js kill <id>` ends the session; `list` shows `exited`.

**Anti-pattern guards**:
- No `commander`/`yargs`. Hand-rolled.
- No silent `try/catch` swallowing errors in CLI handlers. If something fails, write to stderr with `process.exit(1)`.
- Don't reach into `~/.shmerminal/sessions/<id>/inbox.json` directly from `cli.ts`. Go through `sessions.ts` exports.

---

## Phase 3 — Demote `src/shmerm.ts`

**What to implement**: With the host running its own HTTP/WS, `shmerm.ts` is redundant. Two options:

**Decision: delete `src/shmerm.ts`.** Its useful pieces (PAGE template, server, LAN IP) have moved to `sessions.ts`. Leaving it would create two divergent code paths.

- Delete `src/shmerm.ts`.
- Update `package.json` `scripts.dev` from `tsx src/shmerm.ts` → `tsx src/cli.ts run -- bash`.
- Update any imports — `sessions.ts` doesn't import from `shmerm.ts` (only the reverse), so this is clean.

**Verification**:
- `npm run build` succeeds.
- `grep -r "shmerm.ts\|from \"./shmerm" src/` returns nothing.

---

## Phase 4 — Manual happy-path verification

**Procedure** (must run before declaring done):

1. `npm run build`
2. `node dist/cli.js run -- bash` → note the `id`, `view` URL.
3. `curl -s http://127.0.0.1:<port>/view/<token> | head -1` → confirm HTML 200.
4. Open the URL in a browser. Confirm:
   - Watch tab: shows the bash prompt streaming.
   - Type tab: type `echo hello`, press Send → "hello" appears in the terminal.
   - Message agent tab: type "hi from web", Send → message appears in the panel as "waiting for agent".
5. `node dist/cli.js inbox <id>` → returns the pending message; mark as delivered. Re-open browser tab → message shows "agent saw this".
6. `node dist/cli.js reply <id> <msg_id> "got it"` → browser shows reply line.
7. `node dist/cli.js wait-idle <id> --quiet-ms 1000 --timeout-ms 5000` → returns idle event after 1s of quiet.
8. `node dist/cli.js kill <id>` → browser shows `[exit 0]`; `list` shows `exited`.

**Capture**: stderr output of `run`, `list`, and `inbox` into the PR description as evidence.

---

## Phase 5 — Final guards

- `grep -n 'TODO\|FIXME\|XXX' src/` — should find nothing new from this PR.
- `grep -n 'process.stdout.write' src/cli.ts` — every `stdout.write` must be JSON or PTY pass-through; never human prose.
- `grep -n 'console.log' src/` — only acceptable in the `__host__` re-exec error path (existing); no new instances.
- `npm run typecheck` clean.
- README's "Installation / Usage" matches new commands. If not, update README in same PR.

---

## What we are NOT doing in this PR

- No web auth beyond token gating. (CLAUDE.md says no accounts.)
- No `request_end` / `takeover` protocol changes. (Memory 74654 hints at a future redesign — out of scope.)
- No tests. The brief is "happy path working." Tests come later if we keep the architecture.
- No agent-side Python adapter changes.
- No ring buffer scrollback in WS — we already write to `scrollback.log`; sending a tail on connect is good enough.
- No `--readonly` flag plumbing. Skipped for this PR.

---

## Branch / PR strategy

- We're on `mlx-local-agent-for-openclaw-recovery`. PR #1 (shvix v0.1) already merged. We push the CLI work to a new commit on this branch and open PR #2.
- Commit messages: one per phase, contrast-driven matter-of-fact tone.
