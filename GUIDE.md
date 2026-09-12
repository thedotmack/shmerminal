# The shmerm guide

A definitive walk through this repo. Read top to bottom if you've never seen it; jump to a section if you're already familiar.

This guide describes the CLI as it actually ships in `src/`. If you want positioning and marketing prose, read `README.md`. If you want the contributor-facing context Claude Code reads on every turn, read `CLAUDE.md`. This file fills in everything in between.

---

## 1. What shmerm is, in one paragraph

`shmerm` wraps an interactive command (a shell, a REPL, `claude code`, `aider`, a dev server) inside a **detached, durable session**. The wrapped program runs in its own background process with its own pseudo-terminal. The launching process can exit and the program keeps running. Every session gets a token-gated web URL you can open from a phone — three tabs: watch, type, message-the-agent. Optionally, a public HTTPS URL via cloudflared. You drive the session through one-shot CLI subcommands (`send`, `tail`, `wait-idle`, `inbox`, `reply`, `kill`); humans can join the same session by tapping a link.

Tagline: *terminal shmerminal! we got this.* Aspirational name: *The Shtateful Agentic Tool Machine.*

---

## 2. Why this exists

Coding agents — Claude Code, Codex, Aider, Cursor, OpenClaw — all drive shells. The tools they invoke (REPLs, debuggers, builds, dev servers) are stateful. CLIs are stateless from the agent's point of view. Three problems follow:

1. **Sessions die when the agent's process exits.** Context window resets, daemon restarts, laptop closes — the long-running tool dies with it. Every restart was a cold start.
2. **There's no way for a human to watch the middle.** The agent works for ten minutes; you stare at a chat window. Whatever's happening in the wrapped tool is a black box.
3. **There's no way to gently steer.** You either hit Ctrl-C and start over, or you don't intervene at all. There was no "tap on your phone, leave a note" channel.

shmerm answers all three:

- **Detached host process.** The session lives in `~/.shmerminal/sessions/<id>/` with its own PTY. Outlives the launching shell, the agent driving it, terminal closures, sleeps.
- **Live web UI.** Watch every byte of PTY output stream live in a phone-friendly browser tab. One-tap kill button.
- **Inbox channel.** A separate message queue from the keyboard. Humans drop notes in; agents pull them out on the next poll.

Local-first. `npm install -g shmerm`. No accounts. No telemetry. No service to operate.

---

## 3. Mental model

There is **one** session at a time per `<id>`. Anyone holding the ID can take the next turn. The PTY doesn't know whether bytes came from an agent in another datacenter or from your thumb on the Type tab.

```
   Time ─────────────────────────────────────────────────────▶

      ┌────────── one long-lived session (PTY alive) ──────────┐
 agent ─ shmerm send "step 1" ──▶│                             │
                                 │ ◀── tool prints output ──   │
 agent ─ shmerm wait-idle ──────▶│ ◀── (5s of quiet) ───       │
 agent ─ shmerm tail ───────────▶│ ◀── reads scrollback ──     │
 human ─ web UI: Message agent ─▶│   (lands in inbox)          │
 agent ─ shmerm inbox ──────────▶│ ◀── sees the message ──     │
 agent ─ shmerm send "step 2" ──▶│                             │
 human ─ web UI: Type tab ──────▶│   (raw keystrokes)          │
      └────────────────────────────────────────────────────────┘
```

Three properties make it work:

- **Detached.** Crash-safe. The session survives whoever started it.
- **Explicit turns.** `shmerm send` is a discrete event, not a typing stream. Agents reason about one move at a time.
- **Idle-aware reads.** `shmerm wait-idle` blocks until the PTY has been quiet for N milliseconds. Better signal than scraping for prompt strings. Race-free.

shmerm is **not** a tmux replacement. tmux is for humans. shmerm is for agents who sometimes hand off to humans.

---

## 4. Install

```bash
npm install -g shmerm
# optional but recommended for public URLs:
brew install cloudflared          # macOS
# or apt install cloudflared       # debian/ubuntu
```

Requires Node 18+. Works under Bun. Tunnel fallback uses your system `ssh` to talk to Pinggy if `cloudflared` isn't on PATH.

To work on the repo locally:

```bash
git clone https://github.com/thedotmack/shmerm
cd shmerm
npm install
npm run build               # tsc → dist/
node dist/cli.js --help     # smoke test
# or run from source without build:
npm run dev -- run -- bash
```

---

## 5. Your first session (60 seconds)

```bash
$ shmerm run -- python
shmerm session dusty-fern-9c1a
  view  http://127.0.0.1:54213/view/<token>
  lan   http://192.168.1.42:54213/view/<token>
  kill  http://127.0.0.1:54213/kill/<token>
```

Open the `view` URL on your phone (use `lan` if it's a different device on the same wifi). You'll see Python's prompt streaming live.

Drive it from another terminal:

```bash
$ ID=dusty-fern-9c1a
$ shmerm send $ID $'import pandas as pd; df = pd.read_csv("sales.csv")\r'
$ shmerm wait-idle $ID
idle (idle_ms=5012)

$ shmerm send $ID $'df.shape\r'
$ shmerm wait-idle $ID
$ shmerm tail $ID --lines 2
(48291, 12)
>>>
```

**Same Python process. Four separate shell invocations. The dataframe survives.**

Close every terminal. Run `shmerm list` from a fresh shell. The session is still there. Run `shmerm kill $ID` when you're done.

---

## 6. Core concepts

### 6.1 The session

A session is a directory under `~/.shmerminal/sessions/<id>/`:

```
~/.shmerminal/sessions/crimson-otter-7f3a/
  meta.json        host pid, child pid, port, token, status, started_at, last_byte_at, public_url
  host.sock        unix socket — the control plane
  scrollback.log   raw PTY output (rolling, ~1MB)
  inbox.json       human → agent messages with delivery + reply state
```

IDs look like `crimson-otter-7f3a`: `<adjective>-<noun>-<4-hex-digits>`. Pick generators from `ADJ` and `NOUN` arrays in `sessions.ts`.

### 6.2 The host process

When you run `shmerm run -- bash`, the launching `shmerm` process forks a **detached child** (via Node's `child_process.spawn` with `detached: true, stdio: "ignore"`, then `unref()`). The child re-execs itself in `__host__` mode, owns the PTY, runs an HTTP+WS server on an ephemeral port, optionally spawns a tunnel, and listens on `host.sock` for control-plane RPCs from CLI clients.

There is **no global daemon**. One process per session. If one host crashes, others keep going. The host writes `meta.json` three times during boot:

1. Immediately after PTY spawn (port 0).
2. After HTTP `listen()` resolves (real port).
3. After tunnel comes up, with `public_url` (only if `--tunnel` was set).

`startSession()` blocks until the meta has a real port (and `public_url` if requested), so callers never get a useless `:0` URL.

### 6.3 PTY, scrollback, and the rolling log

The wrapped command runs inside a real pseudo-terminal (`node-pty`). Output is fanned out to:

- **`scrollback.log`** on disk, appended as bytes arrive. Rotates when it crosses `2 * 1MB` — the head is dropped, the tail (~1MB) is rewritten in place.
- **Every connected web client** via WebSocket frames `{t: "d", d: <bytes>}`.
- **Every attached CLI** (`shmerm attach`) via the unix socket.

`last_byte_at` in `meta.json` updates on every chunk. `wait-idle` reads this to decide if the tool is "quiet enough."

### 6.4 The three input channels

The mobile UI has three tabs. They are different channels into the same session:

| Tab               | What it does                              | Touches the PTY?       |
| ----------------- | ----------------------------------------- | ---------------------- |
| **Watch**         | Read-only stream                          | No                     |
| **Type**          | Send keystrokes directly to the terminal  | Yes — bypasses agent   |
| **Message agent** | Sends a message to the agent's inbox      | No                     |

Type bypasses the agent. The Message-agent inbox is for cooperative interjections.

### 6.5 The inbox

The inbox is the **load-bearing primitive** for human-in-the-loop. It's a flat JSON array at `inbox.json` with three states per message:

```
pending  →  delivered  →  replied (optional)
```

- **pending**: the human typed it; the agent hasn't read it yet. Renders grey in the UI.
- **delivered**: the agent called `shmerm inbox` (or `inbox --watch` got it). Renders green ("agent saw this"). `delivered_at` is set.
- **replied**: the agent called `shmerm reply <id> <msg_id> "..."`. Reply bubble appears under the message in the web UI.

All inbox writes go through an in-process per-session lock (`withInboxLock`) because the file is read-modify-write and concurrent CLI/WS callers would otherwise clobber each other.

### 6.6 wait-idle: why it exists

The naive approach to "wait for the tool to finish responding" is to scrape for a prompt string. That breaks the moment the tool changes its prompt, your regex misses an ANSI sequence, or the tool prints output mid-prompt.

`wait-idle` is robust:

> Block until the PTY has emitted no output for `--quiet-ms` ms, or `--timeout-ms` ms elapses.

The host samples `last_byte_at` every 500ms (or sooner if the quiet window is short) and replies as soon as the gap is wide enough. If the tool was already idle when you called it, it returns immediately.

Tune the quiet window per-tool:

- Default `5000ms` works for `claude code`, `aider`, builds.
- Lower (`2000ms`) for chatty tools that emit short bursts.
- Raise (`10000ms+`) for tools that pause then resume.

`--timeout-ms` is your safety valve. The default is 120s; bump it when you expect long work. Both flags are millisecond integers.

---

## 7. The agent loop

Every agent-driven shmerm session has the same shape: send, wait for quiet, read, check inbox, decide, send again.

```
        ┌────────────────────────────────────────────┐
        ▼                                            │
   ┌─────────┐    ┌──────────────┐    ┌──────────┐   │
   │  send   │──▶ │  wait-idle   │──▶ │   tail   │   │
   │ (turn)  │    │ (PTY quiet)  │    │ (output) │   │
   └─────────┘    └──────────────┘    └──────────┘   │
                                            │        │
                                            ▼        │
                                      ┌──────────┐   │
                                      │  inbox   │   │  any human
                                      │  check   │   │  message?
                                      └──────────┘   │
                                            │        │
                                            ▼        │
                                      ┌──────────┐   │
                                      │  decide  │───┘
                                      │ next move│
                                      └──────────┘
```

In bash:

```bash
ID=$(shmerm run --tunnel --json -- claude code | jq -r .id)
shmerm send "$ID" 'refactor src/auth.ts to use the sessions module' --enter

while shmerm status "$ID" --json | jq -e '.status == "running"' > /dev/null; do
  shmerm wait-idle "$ID" --quiet-ms 5000 --timeout-ms 600000 --json
  msgs=$(shmerm inbox "$ID" --json)
  if [ "$msgs" != "[]" ]; then
    # human said something — handle it (reply, change plan, forward to LLM, etc.)
    handle "$msgs"
  fi
  decide_next_action_and_send "$ID"
done
```

The loop above can be killed and restarted by a different process at any iteration. The session doesn't notice.

**Always check the inbox before any meaningful decision.** A user who messaged from their phone has waited longer than you have; their message is the most relevant input you'll get on this turn.

---

## 8. CLI reference

Every command. Every flag. What writes to stdout vs stderr.

```
shmerm run [--tunnel] [--json] -- <cmd> [args...]   start a detached session
shmerm list [--json]                                 list sessions
shmerm attach <id>                                   take over (Ctrl-] to detach)
shmerm send <id> <text> [--enter]                    write text to the PTY
shmerm tail <id> [--lines N]                         last N lines of scrollback (default 100)
shmerm wait-idle <id> [--quiet-ms N] [--timeout-ms N] [--json]
shmerm status <id> [--json]                          show session metadata
shmerm urls <id>                                     reprint URLs
shmerm kill <id>                                     terminate the session
shmerm inbox <id> [--json] [--watch]                 read pending inbox messages
shmerm reply <id> <msg_id> <text>                    reply to an inbox message
shmerm help | -h | --help
```

### stdout vs stderr — important

| Subcommand    | stdout                                  | stderr                                 |
| ------------- | --------------------------------------- | -------------------------------------- |
| `run`         | JSON (with `--json`)                    | URLs and human text                    |
| `list`        | JSON (with `--json`)                    | table                                  |
| `attach`      | PTY pass-through                        | detach notice                          |
| `send`        | (nothing)                               | (nothing on success)                   |
| `tail`        | scrollback bytes                        | (nothing)                              |
| `wait-idle`   | JSON (with `--json`)                    | `idle (idle_ms=…)` or `timeout`        |
| `status`      | JSON (with `--json`)                    | key/value lines                        |
| `urls`        | (nothing)                               | URL lines                              |
| `inbox`       | JSON (with `--json`)                    | `[id] ts text` lines                   |
| `reply`       | (nothing)                               | (nothing on success)                   |
| `kill`        | (nothing)                               | (nothing on success)                   |

Rule: **only `attach`, `tail`, and `--json` modes write to stdout**. Everything else is stderr. This keeps `shmerm tail "$ID" | grep …` and `shmerm run --json | jq` clean.

### Subcommand details

#### `shmerm run [--tunnel] [--json] -- <cmd> [args...]`

Starts a detached session. Returns once the host has bound a port (and a tunnel URL, if requested).

- `--tunnel` — request a public HTTPS URL. Sets `SHMERM_TUNNEL=1` for the host, which then runs `cloudflared` (preferred) or falls back to `ssh -R … a.pinggy.io`. If the tunnel doesn't come up in ~20s, the session still starts but `public_url` is absent and stderr warns you.
- `--json` — emit `{id, port, token, view_url, kill_url, public_url}` to stdout instead of human text.
- `--` — separates shmerm flags from the wrapped command's args. Without this, `shmerm run bash --tunnel` would pass `--tunnel` to bash, not toggle the flag. **Use `--` whenever the wrapped command has its own flags.**

#### `shmerm list [--json]`

Lists every session in `~/.shmerminal/sessions/`. Default output is a table on stderr; `--json` is an array on stdout.

#### `shmerm attach <id>`

Forwards your terminal's stdin to the PTY and prints PTY output to your stdout. Press **Ctrl-]** to detach without killing the session.

Internals: opens `host.sock`, sends `{op: "attach"}`, then forwards keystrokes as base64-encoded `{op: "input", data_b64: …}` frames. Base64 is load-bearing — JSON-encoding raw bytes corrupts non-ASCII (arrow keys, option-meta, UTF-8 paste).

#### `shmerm send <id> <text> [--enter]`

Writes `text` to the PTY. With `--enter`, appends `\r`.

Examples:

```bash
shmerm send "$ID" $'ls -la\r'              # Enter
shmerm send "$ID" $'\x03'                   # Ctrl-C
shmerm send "$ID" $'\x04'                   # Ctrl-D
shmerm send "$ID" $'\x1b[A'                 # Up arrow
shmerm send "$ID" 'hello world' --enter     # equivalent to $'hello world\r'
```

`send` is fire-and-forget; the host doesn't reply.

#### `shmerm tail <id> [--lines N]`

Prints the last N lines of `scrollback.log` to stdout. Default is 100. Hard cap is 100,000.

Don't tail more than ~500 lines per call inside an agent loop. If you need more history, the user wants you to summarize, not regurgitate.

#### `shmerm wait-idle <id> [--quiet-ms N] [--timeout-ms N] [--json]`

Blocks. Default `--quiet-ms 5000`, default `--timeout-ms 120000`. Both flags are millisecond integers in `[1, 86_400_000]`.

`--json` outputs `{type:"idle", idle_ms: N, timeout?: true}` to stdout. Without `--json`, prints `idle (idle_ms=N)` or `timeout (idle_ms=N)` to stderr.

**Exit code is 1 on timeout, 0 on idle.** Useful for shell loops.

#### `shmerm status <id> [--json]`

Prints `meta.json`. Contains everything: status, pid, child_pid, port, token, started_at (ms), last_byte_at (ms), public_url, exit_code (when exited).

#### `shmerm urls <id>`

Reprints the URLs (local view, local kill, lan view, lan kill, public view, public kill if applicable) to stderr. No JSON variant — if you want machine output, use `shmerm status --json`.

#### `shmerm kill <id>`

Sends `{op: "kill"}` to the host, which calls `term.kill()`. The host process stays alive for one hour after exit (so the session dir is recoverable for `tail`/`inbox`), then deletes the session directory.

#### `shmerm inbox <id> [--json] [--watch]`

Without `--watch`: one-shot read of all pending (undelivered) messages. The host atomically marks them delivered before returning.

With `--watch`: opens a long-lived unix socket connection, sends `{op: "inbox_watch"}`, and streams every newly-arrived message as a JSON line on stdout (with `--json`) or pretty `[id] ts text` lines on stderr. Stays open until you Ctrl-C.

The `--watch` mode is what `shmerm_agent.py` uses for its background watcher thread.

#### `shmerm reply <id> <msg_id> <text>`

Attaches `text` as a reply to an existing inbox message. Updates `inbox.json`, marks delivered if it wasn't, and broadcasts the updated message to every connected web client so the reply bubble appears in real time.

---

## 9. The web UI

Single HTML page served by the host at `/view/<token>`. No build step, no npm dependencies for the browser side — just a `<script src="cdn.jsdelivr.net/...">` for `xterm.js` plus a `FitAddon`. The UI is in `pageHtml()` in `sessions.ts`.

Layout:

```
┌─ header: ● shmerm  terminal shmerminal!  [Kill] ─┐
│                                                  │
│              xterm.js terminal                   │
│              (live PTY stream)                   │
│                                                  │
├──────────────────────────────────────────────────┤
│  [ Watch ]  [ Type ]  [ Message agent  (3) ]     │
├──────────────────────────────────────────────────┤
│  active panel content                            │
└──────────────────────────────────────────────────┘
```

The WebSocket at `/stream/<token>` carries a small protocol:

| Direction | `t`            | Payload                          |
| --------- | -------------- | -------------------------------- |
| s → c     | `d`            | `{d: <bytes>}` — PTY output      |
| s → c     | `x`            | `{c: <exit_code>}` — exited      |
| s → c     | `inbox`        | `{msgs: InboxMsg[]}` — full sync |
| s → c     | `inbox_one`    | `{msg: InboxMsg}` — single update|
| c → s     | `r`            | `{cols, rows}` — resize          |
| c → s     | `i`            | `{d: <text>}` — Type tab keystrokes |
| c → s     | `inbox_sync`   | request a full inbox snapshot    |
| c → s     | `inbox_send`   | `{text}` — push to inbox         |
| c → s     | `k`            | kill the PTY                     |

The `/kill/<token>` endpoint accepts:

- `GET` → renders a confirmation page with a single `Kill session` button (so a misclicked link doesn't destroy the session).
- `POST` → kills.

The kill URL is **unauthenticated beyond the token**. Treat it like an API key. Don't paste it into chat.

---

## 10. Tunnels

When you pass `--tunnel`, the host tries:

1. **`cloudflared tunnel --url http://localhost:<port>`** — if `cloudflared` is on PATH. Free, no signup, gives you `https://<random>.trycloudflare.com`. Watches stdout/stderr for the URL via a regex, then resolves.
2. **`ssh -p 443 -R0:localhost:<port> a.pinggy.io -T`** — if `ssh` is on PATH. Gives you `https://<random>.<random>.pinggy.link`.
3. Otherwise, throws.

Both are spawned as child processes of the host. When the host exits, the tunnel dies with it (`tunnel.close()` is called from `term.onExit`).

If you didn't pass `--tunnel` originally, you can't add one to a running session — the tunnel is wired up at host boot. Kill the session and start a new one.

---

## 11. Architecture at a glance

```
┌─────────────────────────────────────────────────────────┐
│  ~/.shmerminal/sessions/crimson-otter-7f3a/             │
│    meta.json        host pid, port, token, status       │
│    host.sock        unix socket — control plane         │
│    scrollback.log   PTY output (rolling ~1MB)           │
│    inbox.json       human → agent messages              │
└─────────────────────────────────────────────────────────┘
         ▲                ▲                  ▲
         │                │                  │
   ┌─────┴─────┐    ┌─────┴──────┐    ┌──────┴───────┐
   │ host proc │    │ shmerm CLI │    │ web viewer   │
   │ (detached)│    │ (any agent)│    │ (any phone)  │
   │  • PTY    │    │  send/tail │    │  watch/type/ │
   │  • HTTP   │    │  inbox/    │    │  message     │
   │  • WS     │    │  wait-idle │    │              │
   │  • tunnel │    └────────────┘    └──────────────┘
   └───────────┘
```

Per-session host processes, not a global daemon. Killing a session is local; one crashing host doesn't take others down. PTY is the first backend; browser sessions, Jupyter kernels, and MCP servers are natural next ones — same session model, same inbox, same web viewer, different bytes inside.

---

## 12. Repo layout

```
src/
  cli.ts             the dispatcher — hand-rolled arg parsing, routes subcommands
  sessions.ts        host process model + unix socket control plane + inbox + web UI HTML
  tunnel.ts          cloudflared primary, Pinggy SSH fallback
  shmerm_agent.py    Python adapter for agents (subprocess wrapper around the CLI)
skill/
  SKILL.md           OpenClaw skill manifest (also works for Claude Code skills)
  references/
    cli-reference.md deep-dive command reference
README.md            public framing, quickstart, comparison table
CLAUDE.md            standing context for Claude Code working on this repo
GUIDE.md             this file
package.json         deps: node-pty, ws, that's it
LICENSE              MIT
```

The dependency surface is small on purpose: `node-pty` and `ws`. No bundler. `tsc` produces `dist/`.

---

## 13. Driving from Python

`src/shmerm_agent.py` is a pure-stdlib Python adapter. It shells out to the `shmerm` binary; nothing more.

```python
from shmerm_agent import Session

with Session.resume_or_create("./.agent_state.json",
                              cmd=["claude", "code"],
                              tunnel=True) as sess:
    print(f"session: {sess.id}")

    if sess.fresh:
        sess.send("refactor src/auth.ts to use sessions module\r")

    while sess.is_running():
        sess.wait_idle(quiet_seconds=5, timeout_seconds=300)

        # Pattern 2: drain the background watcher queue.
        for msg in sess.drain():
            print(f"[human via UI]: {msg.text}")
            sess.reply(msg.id, "noted, incorporating now")

        # ... your agent: call LLM, decide, sess.send(...)
```

Two inbox patterns:

- **Pattern 1**: `sess.poll_inbox()` — synchronous, one-shot. Cheap. Call before each LLM turn.
- **Pattern 2**: `sess.start_watcher()` (auto-started by the context manager) — holds `shmerm inbox --watch` open in a background thread, pushes to a queue. Then `sess.drain()` (non-blocking) or `for msg in sess.inbox()` (blocking generator).

> **Heads up**: the `wait_idle` flags this adapter currently passes (`--quiet`, `--timeout` in seconds) don't match the shipped CLI (`--quiet-ms`, `--timeout-ms` in milliseconds). If you use this adapter, either fix the flag names locally or shell out yourself. The Python file is a sketch the CLI grew past; treat it as a template, not a contract.

---

## 14. Driving from any language

Don't want to use the Python adapter? Don't. The CLI is the contract.

```bash
# any language that can shell out: python, ruby, go, rust, bash, …
ID=$(shmerm run --json -- bash | jq -r .id)
shmerm send "$ID" $'echo hello\r'
shmerm wait-idle "$ID" --quiet-ms 2000 --timeout-ms 30000
shmerm tail "$ID" --lines 50
shmerm inbox "$ID" --json
shmerm kill "$ID"
```

That's the entire protocol. JSON in, JSON out (when you ask for it). No SDKs to install.

---

## 15. Common mistakes

**Forgetting `--`.** `shmerm run bash --tunnel` toggles shmerm's `--tunnel`. `shmerm run -- bash --tunnel` passes `--tunnel` to bash. Use `--` whenever the wrapped command has its own flags.

**Forgetting `\r` in `send`.** `shmerm send "$ID" "ls -la"` types the keys but doesn't press Enter. Use `$'ls -la\r'` or `--enter`.

**Polling `tail` in a tight loop.** Don't. Use `wait-idle`. `tail` is for snapshotting after the tool has settled.

**Treating `kill` as cleanup at end of turn.** Sessions outlive turns on purpose. Kill only when the underlying task is done or the user asks.

**Pasting the kill URL into chat.** It's an unauthenticated destroy button beyond the token. Send `view` URLs only unless someone asks for a remote kill switch.

**Spawning a new session every turn.** The whole point is reuse. Always check for an existing session ID (e.g., `<workspace>/.shmerm-state.json` per the SKILL pattern) before calling `shmerm run`.

**Tailing more than ~500 lines.** If you need more, summarize. The user doesn't want a wall of regurgitated output.

---

## 16. Debugging

**Session won't start.** Run the host directly to see its stderr:

```bash
node dist/sessions.js __host__ debug-id bash
```

You'll see `shmerm host debug-id listening` plus the URLs it bound. If it dies before that line, the PTY spawn or HTTP listen failed.

**Tunnel didn't come up.** Check `cloudflared` is on PATH (`which cloudflared`). If it is, run it manually: `cloudflared tunnel --url http://localhost:8080` and watch stdout. Most failures are network/cert issues that show up there.

**`shmerm send` silently does nothing.** The PTY may not be reading. Check `shmerm status $ID --json` — if `status` is `"exited"`, the wrapped command died. Use `shmerm tail $ID --lines 200` to see why.

**Web UI shows `[session closed]` immediately.** The wrapped command exited before you could connect, or the host process died. Check `~/.shmerminal/sessions/<id>/scrollback.log` directly.

**Stale sessions piling up.** `shmerm list` shows everything. Kill what you don't need with `shmerm kill <id>`. Sessions auto-clean their directories one hour after the wrapped command exits, but the host process holds them open in the meantime.

**"No tunnel runner available."** Install `cloudflared`, or ensure `ssh` is on PATH for the Pinggy fallback.

---

## 17. What's load-bearing (don't change without thinking)

These choices are intentional. Read `CLAUDE.md` before touching them.

- **One detached host process per session.** Not a global daemon.
- **Storage tree is `~/.shmerminal/sessions/<id>/{meta.json,host.sock,scrollback.log,inbox.json}`.** Don't add files without a reason.
- **Token in the path, not the query string.** No accounts, no auth header. Token is the entire access control story.
- **stderr for status, stdout untouched.** Wrapped programs own stdout. JSON modes write to stdout; everything else goes to stderr.
- **Three input channels are tabs, not modes.** Watch/Type/Message-agent. Don't collapse them.
- **`wait-idle` is the load-bearing primitive for agents.** Don't replace it with prompt-string scraping.
- **Inbox writes go through `withInboxLock`.** It's a read-modify-write file; concurrent callers will clobber each other otherwise.
- **`startSession` blocks until the host has a real port (and `public_url` if `--tunnel`).** Returning early gives callers junk URLs.
- **`call(id, op, expectFrames=0)` half-closes from our side.** Fire-and-forget ops (input, kill) don't get a response from the server; without `sock.end()`, the promise hangs.
- **Base64 in the attach data plane.** Raw bytes in JSON would corrupt arrow keys, option-meta, and UTF-8 paste.
- **Hosts stay alive for one hour after PTY exit.** So `tail`/`inbox` are recoverable post-mortem. `process.exit` lives inside the cleanup `setTimeout`; moving it out kills the timer.

If you're about to add a dependency, change the storage schema, or introduce a global daemon — pause and ask.

---

## 18. What we are not building

- Not a tmux replacement. tmux is for humans.
- Not a hosted service. Local-first, no accounts, no telemetry.
- Not a multi-agent orchestrator. One session = one wrapped command. Composition happens above us.
- Not a tunnel provider. We just spawn cloudflared and parse its URL.

---

## 19. License

MIT.
