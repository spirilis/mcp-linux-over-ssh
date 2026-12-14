# mcp-linux-over-ssh — implementation todo

Plan of record: `/home/spirilis/.claude/plans/resilient-percolating-curry.md`

## Tasks

- [x] Module scaffold: `go mod init`, dependencies
- [x] `config/config.go` — `ssh:` block parsing, defaults, validation
- [x] `session/transcript.go` — bounded raw-byte ring buffer
- [x] `session/scan.go` — incremental marker/prompt scanning, ANSI + echo stripping
- [x] `session/session.go` — spawn under PTY, handshake, Execute, recovery, lifecycle
- [x] `tools/run_bash.go` — MRTR-confirmed command execution
- [x] `tools/tune_prompt.go` — runtime prompt-regex retuning
- [x] `main.go` — flags, wiring, stdio transport, shutdown
- [x] `Dockerfile` + `build-docker-multi.sh` + `config.yaml.example`
- [x] Unit tests for the scanning/stripping/truncation seams
- [x] Verification: build, vet, tests, local `bash -i` end-to-end, protocol smoke test

## Review

Everything in the plan was built and verified. Four decisions confirmed with the user up
front were implemented as agreed: sentinel + prompt-regex framing, config-driven MRTR
confirmation defaulting to true, opt-in single reconnect, and the transcript resource
paired with a `tune_prompt_regex` tool.

### Verification performed

- `go build ./...`, `go vet ./...` clean.
- `go test ./... -race -count=2` green: 20 unit tests plus 11 integration tests that drive
  a real `bash -i` under a PTY.
- 19-check end-to-end protocol smoke test against the real binary over stdio, covering the
  `params._meta` requirement, the full MRTR confirm/decline/replay cycle, exit-code
  reporting, state persistence between calls, and both resources.
- Multi-platform image built for linux/amd64 + linux/arm64; buildkit logs confirm
  `linux/arm64->amd64` cross-compilation rather than QEMU emulation.
- Containerized server driven over stdio: session reached `ready`, sentinel framing
  negotiated against busybox `sh`, clean exit on stdin close.

### Bugs the tests found (all fixed)

1. **Split OSC escape leaked its payload.** `\x1b]` was matching the "any two-byte escape"
   class, so a half-arrived OSC sequence looked complete and its text ended up in the
   output. The escape classes now exclude every introducer that needs a terminator.
2. **The prompt desynchronised every command.** The shell prints its prompt *after* the
   sentinel marker, so returning on the marker left those bytes to arrive prefixed to the
   next command's output. Added `settle()`.
3. **`settle` could exit before the shell was quiet.** A stale wake-up token made the quiet
   timer measure nothing. Surfaced only under `-race`.
4. **`tune_prompt_regex` reported no matches on a healthy session.** Candidates were tested
   against the transcript, where each prompt is followed by the next command's output on
   the same line. Now tested against recorded idle tails, which is what the live matcher
   sees.
5. **The server outlived its client.** A stdio server must exit when stdin closes; the
   transport reads `os.Stdin` directly and cannot be interrupted. `docker run -i` hung
   forever holding the SSH session. Added `watchStdin`, then `drainingHandler` when the
   first fix turned out to cancel in-flight requests.
6. **`Truncated` under-reported.** Output elided by buffer compaction was not flagged, only
   output shortened by the final truncation.

### Deviations from the plan

- ~~**No `NotifyUpdated` on the status resource.**~~ Resolved: `generic-go-mcp` v0.3.0 tags
  `ResourceRegistry.NotifyUpdated`/`Unregister`, the dependency moved to it, and the status
  resource is pushed to subscribers again. See the follow-up below.
- **`watchStdin` and `drainingHandler` were not in the plan.** Both came out of the
  container test; the plan had assumed signal-only shutdown was acceptable.

### Known limitations

- A command that terminates the shell (`exit`, `logout`) ends the session permanently. The
  tool description warns the model, but nothing enforces it — the shell is the session.
- Interactive/full-screen programs hang until `command_timeout` and then trigger recovery.
- Prompt-regex fragility is inherent to screen-scraping. It is mitigated, not eliminated,
  by the sentinel, the non-fatal `awaiting_prompt` state, and `tune_prompt_regex`.
- The reconnect path (`allow_reconnect: true`) is implemented but has no automated test:
  exercising it needs a session that dies in a way `bash -i` does not readily reproduce.

## Follow-up: generic-go-mcp v0.3.0 — pushing status updates (2026-08-13)

The library tagged v0.3.0, a purely additive release over v0.2.0 that exports
`ResourceRegistry.NotifyUpdated` and `Unregister`. No signature moved, so the upgrade was
`go get github.com/spirilis/generic-go-mcp@v0.3.0` and nothing more.

- [x] Bump the dependency to v0.3.0.
- [x] `SetStateObserver(func(State))` became `SetStatusObserver(func(Status))`. The status
      resource serves more than the state, so the observer now carries the whole snapshot
      and fires on every change to it, not only on state transitions.
- [x] Notify from the paths that change the snapshot without going through `setState`:
      `Execute`'s success path (which moves `commandsRun` and the state under one lock),
      `SetPromptRegex`, and `setSentinel`. Missing the first would have left a subscriber
      believing the session was still busy after every command.
- [x] `main.go` installs the observer *after* `NewServer` — that call is what attaches the
      registry to the notification broker — and calls `NotifyUpdated(statusURI)`.
- [x] `drainingHandler` no longer counts `subscriptions/listen` as work in flight. That
      stream ends only when the transport stops, so a client with a subscription open made
      every shutdown burn the full 10s grace period and warn about it.
- [x] `TestStatusObserverSeesEveryStatusChange` covers the busy edge, the ready edge with
      the command counted, and a prompt-regex install. Verified it fails when either
      notification is removed.
- [x] End-to-end over real stdio: a `subscriptions/listen` on the status URI receives two
      `notifications/resources/updated` across one `run_bash` (busy, then ready), and the
      piped no-subscriber path still drains its responses.

The transcript resource is deliberately left un-notified. It changes on every byte the
shell emits, so the only honest signal would be a flood; a client diagnosing a prompt regex
reads it on demand.

### Review round (same day)

Walked the diff with the user. Four items came out of it:

- [x] **Log volume.** `busy`/`ready` are two lines per command and tell an operator nothing;
      they moved to `Debug`. `dead`/`desynced`/`awaiting_prompt` stay at `Info` with the
      cause attached. Notifications are unaffected by log level.
- [x] **Snapshot ordering documented.** Each snapshot is coherent, but two are not ordered
      against each other — a mutation that snapshots first can be beaten to the callback.
      Harmless for a "go re-read" signal, wrong for anyone treating it as a stream.
- [x] **Batch caveat documented.** `isSubscriptionStream` sniffs `method` from the raw
      frame, so a JSON-RPC batch reads as "not a listen" and gets counted — the safe
      direction, and this binding is one request per line.
- [x] **Death is announced once, with its original cause.** Investigating whether the
      explicit `sess.Close()` could be dropped turned up two real bugs instead, both
      pre-existing:
    - `Close` called `setState(StateDead, "closed")` unconditionally, overwriting the
      *actual* cause of death (`read /dev/ptmx: input/output error`) in both the status
      resource and the log. `setState` now returns early on dead→dead.
    - **`trans.Start`'s failure path exits with `os.Exit` after the shell is spawned**, and
      `os.Exit` skips the deferred `Close` — so the session was never closed and never
      announced dead there. It now closes explicitly before exiting. Leaving a privileged
      bastion session to die of PTY hangup is not good enough.
      `Start` itself cannot leak: it errors only when `spawn` fails.
    - Both `Close` calls in `main.go` stay. The explicit one keeps "shutdown complete"
      honest; the deferred one covers a panic; announcing once makes the pair a no-op.
      Noted in passing: `Close` always returns `nil`, so main's error branch is dead today.
- [x] `TestDeathIsAnnouncedOnceWithItsOriginalCause` kills the PTY under the reader
      goroutine, then closes twice. Verified it fails without the guard: three
      announcements, cause replaced by "closed".

## Parametric connections / multi-session support (2026-08-14) — DONE

Design recorded 2026-08-14 and implemented the same day. This was a genuine architecture
shift: `main.go` used to construct exactly one `session.Session` at startup from a static
`ssh:` block and close over it in every tool/resource handler; the target host and
credentials are now a per-connection choice made at MCP-call time, with an arbitrary number
of such connections live at once.

Plan of record: `/home/spirilis/.claude/plans/ethereal-swimming-popcorn.md`

### Decisions taken before implementation

Four open questions were settled with the user up front, two of them against what the
original design note assumed:

- **Hard cutover, no auto-start.** Nothing spawns at boot and `session_id` is always
  required, rather than keeping a `default` session for configs with no parameters. This
  breaks existing configs' clients by design.
- **`list_sessions` added** (not in the original note). With nothing started at boot, a
  session id exists only in the reply to the `start_session` that created it; a model whose
  context no longer holds that reply would have no way back to a live privileged login.
- **`discover_parameters` dropped.** `start_session`'s input schema is generated from the
  declared parameters instead, so they appear in `tools/list` with their descriptions,
  client-validated, with no extra round trip and no second thing to keep in sync.
- **`start_session` returns immediately**, before the login completes — the same trade the
  startup handshake already makes, for the same reason.
- **Per-parameter allowlist regex + `shquote`** for the injection question, and
  **`max_sessions` (8) with an opt-in `idle_timeout` reaper**.

### What changed

- [x] **`ssh.command` and `ssh.prompt_regex` became Go `text/template` templates**, rendered
      per session against caller-supplied values. `session.Config.Command`/`.PromptRegex` are
      still plain strings by the time they reach `session.New`; the rendering happens one
      layer up, in `config/params.go`.
- [x] **New config schema: `ssh.parameters`**, a list of objects each with `parameter:`,
      `description:` and an optional `pattern:`. Validated at load: names must be valid Go
      template identifiers and unique, patterns must compile, and every `{{.Name}}`
      referenced in either template must resolve to a declared parameter. That last check
      walks the parsed tree for `*parse.FieldNode` rather than matching the source, so
      `{{shquote .x}}` counts as a reference too.
- [x] ~~**New tool `discover_parameters`**~~ — dropped in favour of generating
      `start_session`'s input schema from the declared parameters.
- [x] **New tool `start_session`** — renders the templates, spawns the session, returns the
      id. Ids are random (`s-` + 4 bytes hex), not sequential: an id is the only handle on a
      privileged session, and a counter restarts when the process does. It returns before the
      login completes.
- [x] **New tool `end_session`** — closes the session and removes it; a command in flight is
      cancelled rather than waited for.
- [x] **New tool `list_sessions`** — the readiness check, and the way back to a lost id.
- [x] **`run_bash` gained a required `session_id`.** An unknown or ended id is a normal tool
      error naming `list_sessions`, not a protocol error.
- [x] **`session/manager.go` replaced the single `*session.Session`.** It is MCP-agnostic, so
      it is testable without standing up a server; `SetLifecycleObserver` is how `main.go`
      hangs resource registration off it. Nothing inside the single-shell engine changed to
      permit concurrency — `Session` already self-serialises through its capacity-1 `slot`.
- [x] **Resources became per-session** (`mcp+stdio:///session/{id}/status` and
      `.../transcript`), registered and unregistered with the session. A static
      `mcp+stdio:///sessions` index was added alongside them — see the review for why that
      one turned out to be load-bearing rather than a convenience.
- [x] **`tune_prompt_regex` gained a `session_id`.** The regex is a property of one running
      session now that `prompt_regex` is itself a template.
- [x] **`Session.Start` split into `Spawn` + `Handshake`** so a spawn failure is synchronous
      and reportable while the slow login is not. `Start` remains as the composition.

### Answers to the open questions

- **Command injection.** Treated as a security boundary rather than input hygiene: the
  rendered command reaches `sh -c` *on the server host*, so a metacharacter-carrying value is
  local execution — a different and worse authority than `run_bash`'s deliberate execution on
  the far end — and the values now come from an MCP client rather than from the operator who
  wrote the config. Every value must match its parameter's `pattern:`, defaulting to
  `^[A-Za-z0-9._@:/+-]{1,256}$`. A `shquote` template function covers operators who
  deliberately need to widen it. Rejection errors name the rule and never echo the value back.
- **Caps and reaping.** `ssh.max_sessions` defaults to 8, and dead sessions do not count
  against it, so an unreachable target cannot wedge the server after N attempts.
  `ssh.idle_timeout` defaults to 0 (off): killing a privileged session someone is still
  reasoning about is worse than keeping an idle one, and a stdio server's sessions already
  die with its client.
- **`allow_reconnect` and the `PLAN.md` premise.** Unchanged, per-session, and not in tension
  with anything — each session is still its own one-shot SSH command. Now stated explicitly
  in `CLAUDE.md`, since it is the load-bearing constraint the architecture follows from.
- **`CLAUDE.md`.** Rewritten rather than amended: Project Overview, `session/`, `main.go` and
  Config, plus a new `session/manager.go` section and three new gotchas.

### Review

Everything above was built and verified. Two design points emerged only during implementation
and are worth recording:

1. **The static `mcp+stdio:///sessions` resource is load-bearing.** `mcp/server.go:165`
   advertises a resources capability only when `ResourceRegistry.HasResources()` is true.
   With per-session resources alone, a server with nothing open would tell a client at
   startup that it serves no resources at all — and every pre-2026-07-28 client caches
   capabilities from its `initialize` and never looks again. Confirmed by driving a legacy
   `initialize` against an idle server: it reports `capabilities: [resources, tools]`.
2. **`ListTTLMs` had to drop** from the library's five-minute default to 5s. The resource
   catalog now gains and loses a pair of entries with every session, and a client caching
   `resources/list` for five minutes would not see a session it had just opened.

The reaper also skips `StateStarting` as well as `StateBusy`. A session still logging in was
never handed out, so `lastUsed` never moved for it, and a bastion login with banners and MFA
can outlast a short idle timeout — reaping one mid-handshake would destroy work in progress.
Both states are bounded by their own timeouts, so neither defers reaping indefinitely.

#### Verification performed

- `go build ./...`, `go vet ./...` clean.
- `go test ./... -race -count=2` green: the existing tests plus new ones covering the
  renderer, parameter validation, the manager, and the `Spawn`/`Handshake` split.
- A 35-check end-to-end run over real stdio against the built binary, with the command
  templated to `env MCPLABEL={{.label}} bash --norc --noprofile -i`: the generated schema,
  injection refusal, the cap, readiness, per-session resource registration and removal,
  cross-session isolation of both working directory and environment, exit codes, and clean
  shutdown on stdin close.
- A second 10-check pass with `require_confirmation: true` covering the MRTR round trip (the
  elicitation now names the session and its command line), a per-session
  `subscriptions/listen` seeing busy/ready transitions, and `list_changed` firing on both
  registration and unregistration.
- Legacy (`2025-11-25`) `initialize` → `tools/list` → `resources/list` → `tools/call` smoke
  test through `compat.Overlay`.
- Multi-platform image rebuilt and driven over stdio through a full start → run → end cycle.

#### Bugs found by testing

1. **`idle_timeout: 0` did not parse.** yaml.v3 unmarshals `time.Duration` only from a
   string, so the bare int in the shipped `config.yaml.example` failed with
   `cannot unmarshal !!int 0 into time.Duration`. Caught by actually loading the example
   rather than trusting it; the key is now documented as requiring a unit, and commented out
   since it is the default.
2. **Generated schema descriptions ran together.** An operator's `description:` rarely ends
   in punctuation, so it collided with the appended pattern sentence
   (`...connect through Must match...`). Terminated before appending.
3. **Two test bugs that first looked like product bugs**, both worth keeping the reasoning
   for. `TestManagerEndCancelsACommandInFlight` asserted that the abandoned command returns
   an error — but closing the PTY makes bash SIGHUP its job, print `Hangup`, and then *still
   run the sentinel `printf`*, so the command frames cleanly and reports exit 129. The real
   invariant is promptness, not an error. And the cross-session isolation checks
   substring-matched `/tmp`, which trips when the server's own working directory is under
   `/tmp`; they now compare a session's directory against its own earlier value.

### Follow-up: `--help-config` self-documentation (2026-08-14)

- [x] **`config/examples.go`** — three terse worked configurations (0 parameters / host /
      user + host) plus a notes section covering the pattern default, `shquote`, and the
      keys worth knowing. `--help-config` prints them and exits before the transport exists,
      so stdout is correct there rather than a violation of the no-stdout rule.
- [x] **`Examples()` returns them as data, not as one string**, so they can be tested.
      `config/examples_test.go` loads every example through the real parser, renders it,
      checks the declared parameter count matches what the example claims, verifies each
      pattern accepts the ordinary value for its parameter, and compiles the rendered
      `prompt_regex` — which nothing else does, since a parametric one is deferred past
      `Load`. This is the direct answer to the `idle_timeout: 0` bug above: shipped
      documentation is code, so it gets a test.
- [x] Verified beyond the unit tests by extracting the three YAML blocks back out of
      `--help-config`'s own printed output, substituting only the transport (`ssh` → a local
      shell), and starting a real server on each: they advertise `start_session` schemas
      with no arguments, `host`, and `host`+`user` respectively.

#### Known limitations

- `tools/` still has no Go tests; both constructors take a concrete `*session.Manager`, so a
  test there would spawn real shells. The protocol-level end-to-end covers that ground
  instead, but it is a Python driver in a scratch directory rather than something checked in.
- A parametric `prompt_regex` that cannot compile is only caught at `start_session`, not at
  startup. With no parameters declared the original startup check is unchanged.
- The reconnect path (`allow_reconnect: true`) still has no automated test.

## Feature: administrative disable flag file (2026-08-14)

A file on the server's filesystem that, while it exists, is a kill switch: no new sessions
may be opened, no commands may run on the ones already open, and those sessions are torn
down as soon as they are not mid-command. Removing the file restores normal service.
Entirely optional — omit `ssh.disable_flag_file` and nothing about this exists.

### Tasks

- [x] **`config`** — `ssh.disable_flag_file` (path, empty = feature off) and
      `ssh.disable_flag_poll_interval` (default 5s, bounds only how long an *open* session
      outlives the flag; tool calls stat the file directly and are never stale).
- [x] **`session/gate.go`** — `Gate` interface (`Blocked() error`, nil = permitted) and
      `FlagFileGate`, which stats on demand rather than caching, resolves its path to
      absolute at construction, and **fails closed** on a stat error that is not
      "not exist". `ErrDisabled` is the sentinel; its message is the phrase the request
      asked for, verbatim.
- [x] **`session/manager.go`** — `SetGate(g, poll)`, `Blocked()`, `Gated()`. `Start` checks
      the gate before the cap. A `enforceGate` goroutine polls and ends every session that
      is not `StateBusy`; a busy one is left for a later tick, which is precisely
      "terminated once in-flight commands complete" — nothing new can start on it because
      run_bash consults the gate too. Refactor `idleCandidates` onto a shared `refs()`
      snapshot helper.
- [x] **`tools/start_session.go`, `tools/run_bash.go`** — refuse first thing in the
      handler, before binding arguments, with a message that names the flag file and says
      it needs user intervention. run_bash's check precedes the MRTR elicitation, and is
      re-run on the confirmation replay.
- [x] **`tools/list_sessions.go`** — report the block, so the model can see *why* its
      sessions vanished rather than only that they did. Additive to both the text and the
      structured output.
- [x] **`main.go`** — arm the gate before the tools are registered (their descriptions
      depend on whether one exists), log the resolved absolute path, and warn loudly at
      startup if the flag is already set.
- [x] **Docs** — `config.yaml.example`, `--help-config` notes, `README.md`, `CLAUDE.md`.
- [x] **Tests** — `session/gate_test.go` (runs under `-short`; no shell needed) and manager
      tests for refusal, for busy-session deferral, and for release when the file is removed.
- [x] **Verify** — build, vet, `go test ./... -race`, and an end-to-end run over real stdio
      that creates the flag file mid-session.

### Review

Built as planned; nothing in the design had to change once it met a real shell.

The one decision worth recording is the split enforcement. It would have been simpler to
poll the flag file once and have everything read the cached answer, and it would have been
wrong: a kill switch whose refusal lags by up to a poll interval lets commands through
*after* someone has pulled it, which is the one moment it has to be exact. So the tools and
`Manager.Start` stat the file on every call — a syscall nobody will measure — and the poll
loop exists only for the sessions no call ever touches. `disable_flag_poll_interval` is
documented in those terms, since "how fast does the flag take effect?" otherwise has two
different answers and the config key looks like it controls both.

Second decision: the gate fails **closed**. A stat error that is not "does not exist" —
unreadable parent directory, wedged mount — counts as disabled, and says `could not be
checked` so an operator can tell the two apart. A control that silently disarms itself when
its own check breaks is worse than no control, given what is on the other end of these
sessions.

Third: `list_sessions`, `end_session` and `tune_prompt_regex` are deliberately left working
while blocked. Only opening sessions and executing commands stop. `list_sessions` is where a
model goes to find out why its sessions evaporated, and refusing that would leave it with the
disappearance and no cause — so it reports the block in both its text and its structured
output instead.

### Verification performed

- `go build ./...`, `go vet ./...`, `gofmt -l .` clean.
- `go test ./... -race -count=1` green, including six new `FlagFileGate` tests (which need
  no shell and so run under `-short`) and three new manager tests.
- Mutation-tested the assertion that matters: deleting the `StateBusy` skip from
  `gateCandidates` makes `TestManagerGateTerminatesIdleSessionsAndWaitsForBusyOnes` fail
  with "a session running a command was terminated instead of being left to finish", then
  restored.
- 16-check end-to-end run over the real stdio protocol against the built binary, raising the
  flag file *while a `sleep 6` was in flight*: the tool descriptions carry the warning, the
  in-flight command completed normally, `run_bash` and `start_session` both refused with the
  exact phrase, `list_sessions` kept answering and reported the reason, the session was aged
  out only after its command finished, removing the file restored service with no restart,
  and the server still exited cleanly on stdin close.
- `config.yaml.example` re-loaded through the built binary (`tools/list` against it) after
  the new keys were added, per the lesson that shipped configuration is code.

#### Deliberately not done

- **The `mcp+stdio:///sessions` resource still returns a bare array** and carries no disabled
  flag. Adding one means reshaping it into an object, which is a breaking change to a
  published resource for a signal `list_sessions` already delivers. Worth revisiting if that
  resource is ever versioned for another reason.
- **`serverVersion` was not bumped.** This is a feature, so the next tag should be `v0.3.0`
  and `main.go` must move with it — see the tag == `serverVersion` invariant.

### Follow-up: `is_disabled_by_flag` tool (2026-08-14)

- [x] **`tools/is_disabled.go`** — no arguments, returns `{"disabled": bool}` plus a
      `reason` naming the flag file when true. `ReadOnlyHint`/`IdempotentHint` on,
      `OpenWorldHint` off.
- [x] **Registered in `main.go` only when `mgr.Gated()`.** Its absence from `tools/list` is
      then the answer to whether this server can be stopped that way at all — a missing tool
      cannot be misread, whereas a permanently-false check on every deployment teaches a
      caller to skip it on the ones where it means something.
- [x] The `reason` is withheld when not disabled. There is nothing to act on in that case,
      and the path to a kill switch is not worth handing to a caller that is at that moment
      free to run commands. The server host and an SSH target are usually different machines
      — but nothing in the config guarantees it.
- [x] `disabledToolNote` and the server instructions now point at it, so a model that meets
      a refusal has somewhere to confirm the cause before reporting it.
- [x] Verified: build, vet, gofmt, `go test ./... -race` all clean, and the end-to-end driver
      grew to 26 checks — the tool is advertised only with a flag file configured, reads
      false then true then false again across a raise/clear cycle, withholds the path while
      false, names it while true, and a second server started from a config with no
      `disable_flag_file` advertises exactly the other five tools and not this one.

### Follow-up: scrub "SSH" from protocol text (2026-08-14)

SSH is how a session gets opened; it is not what a session is. Every "SSH session" in
client-facing text was a promise this server does not make, and one that would have to be
broken in the most expensive place — the description a deployed client cached from its
`initialize`.

- [x] **Tool titles** — "Open SSH Session" → "Open Session", "List SSH Sessions" → "List
      Sessions", "Close SSH Session" → "Close Session", "Run Command Over SSH" → "Run Remote
      Command". Both the `Title` and the duplicate in `Annotations.Title`.
- [x] **Tool descriptions** — start_session, list_sessions, end_session, run_bash.
- [x] **`start_session`'s result text** — "The SSH login is still in progress… on a bastion"
      → "The login is still in progress… on a target".
- [x] **Resources** — the index's name and description, and both per-session descriptions.
- [x] **Server instructions.**
- [x] **`session.ErrDead`**, which reaches the client through run_bash. Also corrected while
      there: it still said "restart the server", which stopped being true when sessions
      became per-call. Now "start a new session".
- [x] **`--help-config` needed no prose change.** Every `ssh` in it is the `ssh:` key,
      `ssh.<key>`, an example command value, or this project's name — verified by dumping
      every occurrence with context rather than by reading.
- [x] **Three guard tests**, each mutation-checked by reintroducing an "SSH" and confirming
      the failure message names what to edit: `tools/vocabulary_test.go` (the first Go test
      in that package — it needs no shell, since building a definition spawns nothing),
      `main_test.go`, and a `--help-config` check that permits `ssh` only as configuration.

The `ssh:` config block keeps its name. Renaming it breaks every deployed config for a
cosmetic gain, and an operator writing `command:` is genuinely choosing a transport. SSH is a
configuration concept here, never a protocol one.

#### Verification

- Build, vet, gofmt, `go test ./... -race` clean; the 26-check flag-file end-to-end still
  passes unchanged.
- Drove the real binary over stdio and dumped every title, resource name and the instructions
  from the wire: the only `ssh` left in the whole `initialize` + `tools/list` +
  `resources/list` output is the server's own name, `mcp-linux-over-ssh`.

#### Left alone, deliberately

- `README.md`, `CLAUDE.md` and `config.yaml.example`. These are read by people, describe what
  the server actually does today, and are not protocol.

### Follow-up: `--version` (2026-08-14)

`go install ...@latest` reports what it downloaded and then nothing; there was no way to ask
the resulting binary what it is.

- [x] **`--version`**, checked alongside `--help-config` before `--config` is required, and
      returning before the transport exists (so stdout is correct there).
- [x] **It prints two versions, not one.** `serverVersion` is a constant in `main.go` and is
      what clients are told; `debug.ReadBuildInfo().Main.Version` is what the toolchain
      resolved. Only the second can answer the question that prompted this, and the two are
      maintained by different mechanisms — they drifted in this repo before, when the tags
      read `v0.0.x` and the source said `0.1.0`. A clean release tag that disagrees with the
      constant prints a `WARNING` naming both numbers.
- [x] `releaseVersion` refuses to compare anything with `-` or `+` in it. A pseudo-version,
      a prerelease or a `+dirty` local build is not expected to match the constant, and
      warning on those would make the flag cry wolf on every developer's build.
- [x] Also reports the commit and dirty flag when built from a checkout, the Go version and
      platform, and `mcp.ProtocolVersion` — the last being what someone debugging a client
      handshake actually wants.
- [x] `renderVersion` takes its `*debug.BuildInfo` as a parameter instead of reading it, so
      the drift case is testable. It is the one case a working tree cannot produce.

#### Verification

- Six new tests in `main_test.go` covering the mismatch warning, the four shapes that must
  *not* warn, both provenance shapes (installed vs. checkout), the stripped-binary path, and
  a `releaseVersion` table.
- Eyeballed all four rendered shapes before shipping, not just asserted on substrings.
- Confirmed empirically that `go install github.com/spirilis/mcp-linux-over-ssh@latest`
  resolves to `v0.3.0` — and that the resulting binary rejects `--version`, which is exactly
  the gap this closes.

## Upgrade to generic-go-mcp v0.8.1 (2026-08-21)

The library moved v0.5.0 → v0.8.1 (adding resource templates, `completion/complete`, the
skills extension, `resources/directory/read`, and stdio lifecycle methods). Goal: true this
server up against it and decide what, if anything, is worth adopting.

- [x] **The upgrade itself is drop-in.** `go get` to v0.8.1, then `go build`, `go vet` and the
      full `-race` suite all pass with zero source changes. Nothing this server touches
      changed shape; every new capability is opt-in and nil unless configured.
- [x] **Confirmed the advertised capabilities did not move** — still exactly
      `[resources, tools]` on both the legacy `initialize` diagnostic and `server/discover`.
      This is the one thing an upgrade here must not change silently, since a
      pre-2026-07-28 client caches it from its handshake and never looks again.
- [x] **Adopted `NewStdioTransportWithStreams`.** `watchStdin` now returns the pipe's read end
      and the transport is handed it as an argument, instead of the seam being smuggled in by
      assigning `os.Stdin = pr` before `NewStdioTransport` captured the global. Removes a
      global mutation and an ordering trap.
- [x] **Did *not* adopt `<-trans.Done()` as the stdin-EOF signal, which is what the library's
      own documentation tells you to do.** It deadlocks here — see the lesson below.
- [x] **Adopted `Done()` in the one role it can serve:** after `Stop()`, bounded by a new
      `stopGrace`, so the read loop and every handler have actually unwound before
      `mgr.CloseAll()` runs and "shutdown complete" claims it.
- [x] **Evaluated and declined** resource templates, `completion/complete`,
      `resources/directory/read`, the skills extension, and
      `ResourceContentResult.Meta`/`Annotations`. Reasoning recorded in CLAUDE.md under
      "The v0.8.1 surface this server deliberately does not use", so it is not re-derived.

#### Verification

- `go build`, `go vet`, `gofmt -l`, and `go test ./... -race` all clean.
- Reproduced the `Done()` deadlock in a standalone program against v0.8.1 before designing
  around it: EOF with no subscriber closes `Done()`; EOF with one parked
  `subscriptions/listen` never does.
- End-to-end against a real `bash -i` config: `tools/list` answers and the process exits in
  ~0.3s; the same run with a parked `subscriptions/listen` also exits in ~0.3s with status 0,
  which is the case the naive adoption would have hung on.
- Probed the newly-routed methods: `resources/templates/list` returns an empty list,
  `completion/complete` and `skills/list` return `-32601`.
- `TestWatchStdinReportsEOFWithoutTouchingTheGlobal` added and mutation-checked by
  reintroducing `os.Stdin = pr` (it fails).

## Upgrade to generic-go-mcp v0.11.1 (2026-11-25)

The library moved v0.8.1 → v0.11.1. Goal: take the newest release and decide what, if
anything, in it applies to a stdio-only server.

- [x] **The upgrade is drop-in.** `go get` to v0.11.1 and `go mod tidy`; `go build`, `go vet`
      and the full `-race` suite pass with zero source changes.
- [x] **Scoped what actually changed** by diffing the two module-cache trees. Outside `auth/`,
      `transport/http.go` and the OAuth config struct — none of which this server exercises —
      only `mcp/skills.go` and the capability logic in `mcp/server.go` moved.
      `transport/stream.go`, `transport/stdio.go`, `compat/overlay.go` and `mcp/resources.go`
      are byte-identical (`cmp`).
- [x] **Confirmed the advertised capabilities did not move** — still exactly
      `[resources, tools]` on `server/discover` and on a legacy 2025-11-25 `initialize`.
      `capabilities()` is the one function this server depends on that changed (it now also
      declares `resources` when skills are enabled), so this was checked on the built binary
      rather than inferred.
- [x] **The `Done()` deadlock note still holds.** Not re-reproduced in a standalone program:
      the two transport files it lives in are unchanged, and the library docs still recommend
      the `<-trans.Done()` pattern. CLAUDE.md and the `watchStdin` comment now say so.
- [ ] **Open decision: the skills extension.** Declined at v0.8.1 as an unmerged draft; it is
      now Beta and v0.11.0 is the first tag with the wire shape hosts accept. Not adopted in
      this pass because it changes what the server advertises. Costs and the case for it are
      in CLAUDE.md under "The v0.11.1 surface this server deliberately does not use".
- [ ] **Release.** `serverVersion` is still `0.4.0` and nothing is tagged, so
      `go install …@latest` does not carry this upgrade yet.

#### Verification

- `go build`, `go vet`, `gofmt -l`, and `go test ./... -race` all clean.
- End-to-end on the built binary against a `bash -i` config: `tools/list` lists the five
  tools; `skills/list` and `completion/complete` answer `-32601`; `resources/templates/list`
  returns an empty list.
- EOF with a parked `subscriptions/listen` exits 0 in ~0.6s (0.3s of which is the driver's
  own sleep before closing stdin).

## Skills from disk, HTTP for kagent agents, image and chart (2026-11-25)

Goal: make this deployable "in specific places" to extend what agents can reach — serve
operator-written skills, accept kagent agents over HTTP with actor JWT (never anonymous),
and ship a Dockerfile and Helm chart with Gateway API, cert-manager and optional in-pod TLS.

- [x] **`--skills <dir>`**, repeatable; a directory holding a `SKILL.md` or a directory of
      such directories. Follows symlinks and skips dot-entries so a ConfigMap mount works.
- [x] **`server.mode: http`** with actor JWT as the only credential. No anonymous mode, no
      OAuth (an `auth:` block is a startup error), no static token.
- [x] **Sessions scoped to their caller** (Agent + kagent session), in `session.Manager`.
      Not asked for; it is what going multi-caller requires. Stdio is unchanged.
- [x] **`ssh.idle_timeout` required in http mode** — nothing else ends an orphan there.
- [x] **Optional in-process TLS** with hot-reloaded certificate files.
- [x] **Dockerfile** updated (still alpine; needs `sh`, `ssh` and a passwd entry).
- [x] **Chart** `charts/mcp-linux-over-ssh`: Gateway API (route, redirect, ReferenceGrant,
      BackendTLSPolicy), two cert-manager Certificates, `tls.volume` for other sources,
      `skills.inject[]` and `skills.configMaps[]`, `~/.ssh` from a Secret.
- [x] `serverVersion` and chart `appVersion` bumped to 0.5.0 together, with a test tying them.
- [ ] **Not done:** a discover-only credential (so kagent's UI can list tools); additional
      issuers for other clusters; SPIFFE beyond the generic `tls.volume` hook;
      `resources/list` still enumerates every caller's session URIs (inert, but visible).
      Nothing is committed, tagged or pushed.
- [x] **Change notifications clamped to their owner** (follow-up, same day): `notify.go`.
      Per-session URIs are dropped from a non-owner's subscription; index updates and
      `list_changed` are relayed only to the owner whose change caused them. Covers the
      legacy GET stream. Stdio untouched.

#### Verification

- `go build`, `go vet`, `gofmt -l` clean; `go test ./... -race` green across all 7 packages.
- Anonymous denial observed on the served handler and on the running image: no token, a
  garbage bearer, a forged JWT and a legacy `initialize` all get 401; an Agent off the
  allowlist gets 403; `/healthz` and `/readyz` answer without a token.
- Isolation observed over real HTTP with real shells, as another Agent, another
  conversation of the same Agent, and a legacy-era client. Mutation-checked: removing the
  owner comparison, the resource check, or the `AuthService` assignment each fails a test.
- Skills: kubelet-layout fixture (hidden `..data`, symlinked entries) loads; every file read
  back through `resources/read` matches its manifest digest and size.
- The `skills.inject` example from the request, verbatim, renders and loads in the real
  loader; the README's example values render and lint.
- Image built for linux/amd64 and linux/arm64; run read-only as uid 1000 with all
  capabilities dropped, using the chart's rendered config and both skill mount shapes:
  starts, serves 2 skills, exits 0 on SIGTERM. HTTP mode without `actor_jwt` exits 1.
- SSH key rule the chart depends on, checked on the image's OpenSSH 10.0: a root-owned
  0440 key readable through the group loads; a self-owned 0440 key is rejected.
- Full chart render (Gateway, redirect, both Certificates, BackendTLSPolicy,
  ReferenceGrant, ClusterTrustBundle projection) passes `kubectl apply --dry-run=server`
  on linode and apollo. Nothing was installed.
- Stdio unchanged: capabilities `[resources, tools]` without `--skills`; EOF with a parked
  `subscriptions/listen` still exits 0 in ~0.6s.
- In-process TLS on the image, from the config the chart renders for `tls.existingSecret`:
  `/healthz` answers over HTTPS with the certificate verified, an anonymous POST still gets
  401, and plain HTTP to that port is refused.
- A real session inside the image over stdio, read-only root, uid 1000, capabilities
  dropped: `start_session` reaches `ready`, `run_bash` returns exit 0, `ssh` is on the path.
- **Not verified:** a real actor JWT from a real Substrate issuer, the kagent controller
  lookup against a real controller, or a real pod. The auth path is tested against fakes.

## Upgrade to generic-go-mcp v0.12.0, and static tokens (2026-11-27)

Goal: take v0.12.0 (as kube-baker and genome-vcf-mcp did), and add app-side static bearer
tokens with discover-only, ported from mcp-kube-baker. No OAuth: an `auth:` block stays a
startup error.

- [x] **The upgrade is drop-in.** `go get` v0.12.0, `go mod tidy`; build, vet and the race
      suite pass untouched. v0.12.0 is OAuth providers/rules/roles; none of it is linked.
- [x] **The one change that reaches this server:** `tools/call` refuses `inputResponses`
      without the `requestState` that asked for them. Against v0.11.1 a pre-confirmed
      `run_bash` executed its command, skipping `require_confirmation`.
      `TestRunBashCannotBePreConfirmed` pins it (fails on v0.11.1, verified) and drives the
      real round trip too.
- [x] **Static tokens** (`static_tokens: [{name, token_file, discover_only}]`): checked first,
      SHA-256 digests in constant time; ≥32 chars, not JWT-shaped, unique names and values.
      Either credential alone is enough for http mode; the three "never anonymous" locks
      (`validateTransport`, `authn.New`, `newHTTPHandler`) now mean "actor JWT or static
      tokens". `buildAuthenticator` builds no verifier/resolver when `actor_jwt` is off.
- [x] **Ownership:** a static token's owner is `static:<name>`. Every holder shares its
      sessions, two tokens never do. `TestHTTPStaticTokenSessions`; static callers added as
      outsiders to `TestHTTPSessionsBelongToTheirCaller` and
      `TestHTTPNotificationsStayWithTheirOwner`.
- [x] **Discover-only:** `authn/scope.go` from kube-baker (with `skills/list`). Every principal
      has a Scope; agents get full. `TestHTTPDiscoverOnlyToken` on the assembled stack, both
      eras: start_session, list_sessions, run_bash, resources/read, subscriptions/listen all
      403 / -32003, and no session opened. Mutation: removing the gate fails it and the authn
      tests.
- [x] **Chart:** `actorJwt.enabled` (default true, so existing values render unchanged);
      `staticTokens[]` in kube-baker's shape, subPath mounts, managed Secret for inline
      tokens with a checksum; the render fails with neither credential.
      `TestChartStaticTokens` loads the rendered config and starts authn on it.
- [x] Docs: CLAUDE.md (HTTP mode, ownership, chart, v0.12.0 notes, skill reference), README,
      config.yaml.example, `--help-config`, NOTES.
- [x] Versions: app 0.5.1, chart 0.1.1.

### Review

Verified: `go vet`, `go test ./... -race`, `helm lint` (defaults; static only), client
dry-run NOTES both ways. Real binary on `config.yaml.example` switched to http with its
static_tokens block uncommented: the full token lists tools and opens a session; the
discover-only token lists, and `tools/call` gets 403 / -32003 with a WARN naming it; a
wrong token and no token get 401; startup logs each token and its scope.

After review: a `static_tokens` entry with an unknown key (e.g. the chart's `discoverOnly`
spelling) loaded as a full-scope token; now a startup error. `actorJwt.enabled` counts as on
unless explicitly false, so `--reuse-values` from chart 0.1.0 keeps agents. A discover-only
token's legacy GET stream is pinned silent in `TestHTTPNotificationsStayWithTheirOwner`.

Not done: discover-only *agents* (an actor_jwt allowlist entry granting only listing);
kagent cannot present a discover-only token yet. `resources/list` shows a discover-only
token every live session's URI (inert ids, as for any caller). No image built; no tag.

## Upgrade to generic-go-mcp v0.14.1 (2026-12-13)

- [x] `go get` v0.14.1 (from v0.12.0), `go mod tidy`; build, vet and the race suite pass untouched.
- [x] `compat.Config.PrincipalFromContext = serverCfg.PrincipalFromContext`: legacy sessions belong to
      their caller over HTTP. `TestHTTPLegacySessionBelongsToItsCaller` (verified failing without it).
- [x] `watchStdin` kept; its comment and the CLAUDE.md pitfall now say why (bounded drain), since the
      listen-at-EOF deadlock is fixed upstream.
- [x] Docs: CLAUDE.md v0.14.1 section. Versions: app 0.5.2, chart 0.1.2.

## Upgrade to generic-go-mcp v0.15.1 (2026-12-13)

- [x] `go get` v0.15.1 (from v0.14.1), `go mod tidy`. No code change: v0.15.x is mostly OAuth, which this
      server does not link.
- [x] CLAUDE.md: v0.15.1 section (listen caps per principal, MRTR answers limited to asked keys,
      duplicated `Mcp-*` headers are a 400). Versions: app 0.5.3, chart 0.1.3.
- [x] gofmt, build, vet, `go test -race -count=1 ./...` (225 tests, none skipped), `helm lint`.
- Not deployed anywhere, so no deploy.
