# Changelog

Notable changes, newest first. Each entry says what is verified and what is
not, because that distinction matters more than the feature list.

## Unreleased

## 0.5.3 — 2026-11-27

**ts-moveables v1.12.1, carrying core v0.28.0.** The ts-moveables pin moves
from 572b050 (core v0.9.0) to e62c07f, the v1.12.1 tag, whose vendored core is
v0.28.0; `TS_MOVEABLES_GIT_TAG` in CMakeLists.txt and `TS_MOVEABLES_TAG` in
ci.yml move in step. Nothing super-log uses needed a change. VERIFIED on macOS
against the fetched pin (not the sibling checkout), with `-Werror`: the
DEVELOPMENT build of the hub, the imgui viewer and the SDK; the PRODUCTION
inert-shell compile test (exit 0, dropped 0); and the mode guards that reject
neither and both. NOT run here: `scripts/smoke.sh` and the Ubuntu build.

**A CUDA tailer: `superlog-cuda`.** A CUDA program's faults, device output and
kernel timings on `cuda.<app>`, built for debugging `snicholls-gpu` on the GPU
box over ssh. It links no CUDA and installs nothing — it wraps or tails the
program and reads what the program, the driver, `compute-sanitizer` and `nsys`
already print, driving tools found via `--cuda-bin` (default
`/usr/local/cuda/bin`), not PATH. It catches the fault **at the synchronise** —
an illegal address or launch/sync failure, a `compute-sanitizer` finding, an
NVRTC compile error, a driver/toolkit toolchain mismatch — each an
edge-triggered ERROR that announces recovery on a clean next run; the
recoverable ones (a first `cudaGetLastError`, an invalid-argument launch, a
benchmark `fairness check FAILED`/`differs`) are WARN; kernel times and output
are DEBUG. The signature catch: a **host-side segfault that `compute-sanitizer`
passes with "0 errors"** is reported as a host crash, not a device fault, and
`--gdb` grabs the backtrace. `--nsys` turns nsys's `cuda_gpu_kern_sum` table
into `cuda.kernel_ms`/`_pct`/`_count` `{kernel=…}` metrics to compare run
against run. Ships with the three README spots, the MCP `stream_guide` entry
and `cuda-fault` playbook, the `cuda.<app>` row in docs/PROTOCOL.md, and
`tests/cuda.test.mjs`. VERIFIED: ten real-hub subprocess tests here (driver
faults and the edge-trigger, sanitizer + recovery, the nsys CSV → metrics with
a quoted-comma kernel name, host-crash-vs-device-fault via a real SIGSEGV,
NVRTC, toolchain, the wrapped exceptions at their levels, and gtest leveling),
AND a first real run on an RTX PRO 4000 (CUDA 13.3) over ssh: a 26-case
GoogleTest suite reached `cuda.snicholls_gpu_cuda_tests`. WRITTEN, not yet
hardware-verified: the `--sanitizer`, `--nsys` and `--gdb` spawning on the GPU
box — their PARSERS are verified against captured real output, the live
invocation is still to be exercised.

## 0.5.2 — 2026-11-12

**`superlog-log` now lands on PATH in the Debian packages.** The `.deb` install
loop wrapped only `superlog-*.mjs`, but `superlog-log` is a plain POSIX shell
tailer - it has to run where there is no Node - so it was silently dropped from
`/usr/bin`. The release pipeline's install-and-run check caught it
(`MISSING ON PATH: superlog-log`) and refused every `.deb`, which is why the
0.5.1 pipeline could not publish. `build-deb.sh` now symlinks every non-`.mjs`
tailer onto PATH, matching what the rpm spec and the Homebrew formula already do
(their legs passed the same assertion). VERIFIED: the 0.5.2 `.deb` built and
installed into a fresh ubuntu:24.04 container, all 51 tailer commands on PATH
including `superlog-log`, and the hub answered `/healthz` - the exact check CI
runs, run here in Docker before the tag.

## 0.5.1 — 2026-11-11

**A backing store for the feed: `superlog-store` (SQLite + Postgres).** An
optional outlet that tails the journal and writes every event into an external
database, so the bench's history is queryable in SQL beside the NDJSON journal -
and it stays dependency-free by writing through the database's OWN CLI
(`sqlite3`, `psql`), which you install, invoked as a subprocess like the tailers
already shell out to git and docker. It tails the JOURNAL (the complete on-disk
record, not lossy `/ws`), resumes from a persisted cursor, and a primary key
`(epoch,hub_seq,idx)` makes replay idempotent. Auto-starts from `.env`
(`SUPER_LOG_STORE=sqlite|postgres`). It reports its own ceiling honestly on
`store.<host>.<backend>` - rows written, queue depth, lag, and a WARN when it
drops because the DB could not keep up - which is the honest upsell to super-log
Cloud (managed ingest, no ceiling). MIT: BYO-database self-hosting, the same
category as the OTLP export. Design in docs/proposals/backing-store.md. VERIFIED:
tests/store.test.mjs drives the SQLite path end to end (journal follower -> row
expansion -> escaping -> sqlite3 -> rows, plus idempotent replay); the Postgres
path is **verified live** against a real Postgres over mTLS - rows land with
`::jsonb` intact and `ON CONFLICT` deduping a replay. MySQL, ClickHouse and a
COPY fast-path are next; RocksDB is out (no zero-dependency streaming CLI).

**Runtime crashes on the bench: `superlog-crash`.** A process that segfaults says
nothing to your logs - it is gone before it can - so the evidence lands in the
OS's crash reporter instead (a macOS `.ips`, a Linux core via `coredumpctl`, a
Windows WER `.dmp`). This watches those and, the instant a new one appears,
publishes ONE ERROR on `crash.<host>.<process>` carrying the signal, the
exception and the faulting thread's top frames - so a crash shows up beside the
build that produced it and the service that just went quiet, instead of being
read by hand out of a report nobody opened. First poll is a silent baseline;
`--backfill N` replays the newest few; `--include NAME` filters by process. Zero
dependency - the OS's own reporter, and `coredumpctl` on Linux. VERIFIED:
tests/crash.test.mjs drives it against a live hub off a synthetic report, and on
this bench it captured a real SIGSEGV with the ImageIO frames intact, end to end.

**The in-editor viewers reach the hub again, and a busy bench scrolls.** The
React viewer embedded in the editor extensions loads from a `vscode-webview://`
origin the hub's Origin check did not trust, so it rendered but never connected;
the hub now trusts that origin. And the firehose followed new lines by moving the
wrong element, so under load the view pinned itself and would not move - follow
now drives the scroll container's own offset. VERIFIED by hand: the embedded
viewer connecting to a live hub, and the bench tracking a firehose.

**The hub and viewer build on ts-moveables v1.5.1.** The pinned C++ dependency
moved from v1.2.1 to v1.5.1 - seqlock, task_graph and a vendored snicholls-core -
in both the CMake FetchContent fallback and CI. No super-log source or wire
change rode with it: a clean rebuild of the hub and viewer passes every hub and
wire test, so no behaviour moved. VERIFIED: clean build + the hub/wire suites of
`npm test` green.

## 0.5.0 — 2026-10-01

**Git, correlated with what the bench saw.** `superlog git install-hooks` writes
a `post-commit` hook that stamps a `git.commit` frame on the bench the instant a
commit lands — the same `change:commit` shape as the `superlog-git` watcher, so a
hook-stamped commit and a watcher-noticed one are interchangeable on the
timeline. `superlog git recall <commit>` then replays every log the bench
collected **between that commit and the next** on the line of descent — the
build, the tests, the services that flapped — which answers "what was happening
when I made this change?" It reads the LOCAL journal; durable recall across
sealed segments and other hosts is the Cloud console. A companion fix to the
journal reader makes it usable at scale: `readFrames` now skips whole journal
files whose mtime predates `--since`, so a `--since <recent>` scan (and so
`recall`) reads only the recent files — on the 68 GB journal on this bench,
recall dropped from over two minutes to under a second, and every
`superlog-search --since` benefits. VERIFIED: `tests/git-hooks.test.mjs` drives
install-hooks → a real commit → the frame landing on a live hub (subject, sha,
author, branch, clean-tree flag), hook idempotence, a foreign hook preserved,
uninstall, and recall retrieving an in-window log; the journal, history, cli and
git-watcher suites stay green. MIT throughout — the local half only.

**A drop-in SLF4J backend for the JVM — plus Log4j 2 and Logback appenders.**
The core Java SDK reached only `java.util.logging`; most Java shops route
through SLF4J/Logback/Log4j 2, so the SDK's own "anti-log4j" pitch under-reached
its audience. Now shipped in `sdk/java/integrations`, each compiled only against
the library it bridges (which the app already has, so the core stays
zero-dependency): **`superlog-slf4j`, an SLF4J 2.0 service provider** — remove
`logback-classic` (or `log4j-slf4j2-impl`), drop this in, and every
`org.slf4j.Logger` call, and every Log4j-2-API/JUL call bridged onto SLF4J,
reaches the bench with **no code change** (the honest form of "drop-in
replacement for your logging backend"); and **Logback and Log4j 2 appenders**
(programmatic or via `logback.xml`/`log4j2.xml`) for keeping your framework and
adding the bench beside it. It is not a reimplementation of those frameworks —
no config parsing, no file rolling, no layouts; super-log is a bench, so the
drop-in gets your lines *to the bench*, and you keep any file appenders you
still want. VERIFIED: tests/java-integrations.test.mjs compiles all three
against their libraries and drives the SLF4J drop-in end to end — a plain SLF4J
program with **no logback on the classpath** lands INFO/WARN/ERROR on the bench
with MDC and the throwable stack as fields.

**OpenTelemetry, now both directions.** `superlog-otlp` already accepted OTLP
*in*; `superlog-otlp-export` sends it *out* — it reads the hub over `/ws` and
POSTs OTLP/JSON to any collector or vendor, so the bench feeds the rest of your
observability stack instead of walling it off. Every event becomes an OTLP
`LogRecord` (severity band inverted, `service.name` from `origin.app`, fields as
attributes, a 32-hex `trace` as `traceId`); a bench `metric` event becomes an
OTLP gauge point. JSON only, on purpose — it is what every collector accepts;
gRPC/protobuf backends are one OTel Collector hop away (both bridge directions
are in the new [docs/OTLP.md](docs/OTLP.md)). The bench has no spans of its own,
so traces are not exported, and histograms stay summarized to count+sum in both
directions — a deliberate limit, not a gap. Bounded queue, drop-oldest,
never blocks the bench on a slow backend. VERIFIED: tests/otlp-export.test.mjs
drives the real exporter against a real hub and a stand-in OTLP server — a bench
event arrives as a well-formed `LogRecord` (severity/body/service.name/traceId/
attributes, auth header intact) and a metric as a gauge point.

**`SN_ALARM` — raise a first-class alarm straight from code, in any language.**
Until now the Alarms panel filled only from `superlog-alert`'s rules or a
production webhook through the `superlog-alarm` gateway; from code the best you
could do was write a WARN and hope a rule caught it. `SN_ALARM("…")` (and its
per-language equivalent) says it outright — it emits on `alert.native.<key>`,
the third `alert.*` source beside the rules engine and the gateway, which the
viewers' blotter reads and dedups by `fields.key`. CRITICAL fires it, an INFO
`RECOVERED` clears it; the bare form keys off the call site and edge-triggers, so
a hot loop is one alarm, not a flood. It posts straight to the hub (immediate,
local — cross-process dedup/repeat/recovery is still the gateway's job) and is
deliberately not silenced by PRODUCTION mode, because an alarm you asked for must
not go quiet in production. The primitive is in **every SDK**, and every demo client fires one on a cadence
so the Alarms panel has something to show: C++, JS/TS (Node, Expo/React-Native,
browser, web), Python, Go, Rust, Ruby, Perl, Lua, C (and Zig and COBOL riding
it), Java and Scala, Swift (and Metal), C#, Haskell, Lean, OCaml, Fortran, CUDA,
and POSIX `sh`. Two SDK-specific carve-outs, documented in the code: the
minimalist **C** SDK keeps its zero-wire PRODUCTION promise (CI greps the prod
binary for `ingest`), so its native alarm is development-mode; and in every
language the alarm otherwise fires in production too. VERIFIED: tests/sn-alarm
.test.mjs runs the real C++ demo against a real hub and asserts a CRITICAL lands
on `alert.native.cpp.demo` with `tag:"alarm"` and the dedup key, and an INFO
`RECOVERED` closes it — where the blotter reads; and each demo was driven against
a real hub and its `alert.native.<lang>.demo` fire+recover observed (C++, JS,
Python, Go, Rust, Ruby, Perl, Lua, C, Zig, COBOL, Java, Swift, C#, Haskell,
Fortran, sh; Scala/Metal/Lean/OCaml/CUDA mirror a verified sibling's path).

**A busy bench no longer leaves the viewers' state windows blank — a firehose
can't crush the quiet streams out of view.** The hub's ring is per-topic, so a
600-line/second producer is expensive only to itself — but the wildcard replay
ride a single global ring, and a plain `GET /recent?limit=N` returns the newest
`N` events *globally*, so a once-every-five-minutes `host.<h>.versions`,
`usb.<h>` or `net.<h>.topology` row was crowded out of every wildcard read.
Behind a live bench the viewers' Versions, Devices and Topology windows sat
blank even though the hub still held the data. New: `GET /recent?snapshot=1`
hands back each topic's *own* newest slice (`limit` becomes the per-topic cap),
a fair board seed. Both viewers fetch it on connect so a window that just opened
is as populated as the hub can make it; the web viewer additionally keeps a
per-topic ring so the state/board panels read a fair view the firehose can never
evict, leaving only the Log firehose on the raw global tail. VERIFIED:
tests/snapshot.test.mjs drives a real hub — a global `limit=50` read drops a
quiet topic a 120-event firehose buried, while `snapshot=1` keeps it and its
payload intact and carries a live cursor; the protocol and epoch suites stay
green after `recent_ring::query()` was refactored onto the shared serializer;
on a live bench `snapshot=1` returns the versions/usb/topology rows a global
read omits, and the restarted ImGui viewer seeds all of them on connect. NOT
covered by an automated UI test: that the rendered panels then fill — confirmed
by hand.

**The MCP server now reports its real version.** `serverInfo.version` in the
`initialize` handshake was hardcoded `0.1.0` while the package and the registry
shipped `0.4.x`; an agent that reasons about the server from its version was
reading a lie. It now tracks the package version (the same value `--version`
prints), and `stream_guide`'s advertised entry list is built from the guide
itself, so it can never fall behind the 29 streams / 8 playbooks it can actually
answer. VERIFIED: tests/agents.test.mjs asserts the handshake version equals the
package version over real MCP stdio.

## 0.4.0 — 2026-09-11

**The hub now checks `Origin` on both doors — a web page can no longer read or
forge your streams.** Browsers do not apply the same-origin policy to
WebSockets, and a `text/plain` `POST` is a CORS-simple request with no
preflight — so any page you happened to have open could open
`ws://127.0.0.1:7333/ws` and read every stream, or forge events into any topic
with a no-cors `POST`, against a loopback-bound hub that checked nothing. Both
the `/ws` upgrade and the `/ingest` publish now check the `Origin` header before
they act, secure by default: no `Origin` (a CLI, an SDK, a webhook sender) and a
loopback `Origin` (your viewer) are allowed, any other site gets `403`. The
check lives in ts-moveables (pinned to **v1.1.2**, `3f8e412`); the hub's own
`/ingest` route, which shadows ts-moveables' guarded one, applies the same
policy. No CORS handshake and no change to the browser SDK's no-cors write were
needed — a browser attaches `Origin` and page script cannot suppress it, so
checking it is enough. This is **not** a defence against a non-browser process
already on the machine (no-`Origin` is allowed, and such a process has local
code execution) — a boundary this check was never at; see SECURITY.md. With
ts-moveables now bounding the replay ring by bytes too (`ring_bytes`, 8MB
default), `ring_capacity` returns to 1024. VERIFIED: tests/ws-origin.test.mjs
drives a real hub with a raw RFC6455 handshake and a forged `POST` — a foreign
`Origin` is refused at both doors (and never reaches `/recent`), a loopback
lookalike (`127.0.0.1.evil.example`) is refused, and the no-`Origin`/loopback
controls still connect and write.

**A real `superlog` CLI: read the bench, manage the tailers, pipe a stream.**
`superlog` used to be only a `tee`, and a bare `superlog` on a terminal hung
waiting on stdin — the first thing a new user typed did nothing. It is now a
proper CLI, shaped after the tools that got this right (docker, systemctl, pm2):

- **Read the bench, piped to jq.** `superlog alarms`, `versions`, `servers`,
  `prs`, `rpc`, `topology`, `connections`, `ports`, `webhooks`, `agents`,
  `devices`, `gpu` show the latest state per key — readable on a terminal, NDJSON
  when piped, so `superlog alarms | jq` just works. `superlog status` shows what
  is running and the hub's health.
- **Manage tailers.** `superlog start <tailer>` runs one in the background with
  its pid and log tracked under `~/.superlog`; `stop`, `restart`, `logs` and
  `list` follow. Options pass straight through (`superlog start versions --ssh
  web1`). Every tailer still runs directly as `npm run <name>`.
- **Streams and cloud.** `<cmd> | superlog tee` is the tee (moved off the bare
  command); `superlog login` opens Cloud in a browser; `superlog billing` says
  **free forever** unless the optional cloud client is installed. `superlog` and
  `superlog help` print the command list rather than hanging.

The tailer and read lists are generated from disk, so help can never drift from
what is installed. The `superlog` bin now points at tailers/bin/superlog.mjs;
`superlog tee` is the tee. Full reference in docs/CLI.md.

**The journal no longer dies when the hub restarts.** superlog-journal is the
bench's durable record and a `/ws` subscriber that dedups on the hub's seq — but
the seq resets to 0 when the hub restarts, so a cursor carried across that
restart sat above every new frame and the journal dropped the entire new
lifetime as "replay". It went silently dead exactly when the hub bounced, which
is when its evidence matters most: observed live on this bench — **11 hours of
nothing recorded while `launchctl` still reported the service healthy** and the
crash a developer needed had aged out of the minutes-deep ring. It now reads the
hub's `epoch` on `/healthz` before subscribing (the `/ws` frames carry no epoch
yet) and resets its cursor when the epoch changes, so a restart is recorded from
its first frame. VERIFIED: tests/journal.test.mjs restarts a real hub on the same
port and asserts the post-restart lifetime is journaled; neuter-gated (disabling
the reset drops the second lifetime and fails the test).

**Crash capture keeps the whole stack — and the component stack too.** A React
Native red-box runs 100+ frames through the bridge and its component path is
often what actually names the broken screen, but the SDK clipped the JS stack to
40 frames and the component stack to 20 lines — so a crash arrived truncated,
missing the part you wanted to paste. Both caps are lifted (JS stack to 200
frames, component stack to 80 lines, still bounded and still flagged
`stack_truncated` past that). And the README now says plainly what captures
what: uncaught throws chain through `ErrorUtils` / the browser handlers, but a
render error a **component boundary catches never reaches them** — wrap the tree
in `SuperLogErrorBoundary` (or forward your own boundary's `componentDidCatch` to
`log.exception`) to land the component stack, which no JS stack contains.

**Viewer copy is capped, so a paste can't crash what it lands in.** A "copy"
that grabbed the whole visible firehose produced a multi-megabyte blob, and
pasting that into an LLM or any endpoint with a 4 MB body limit crashed it (a
real `413 body exceeds 4194304 bytes` on the bench). Both viewers now offer copy
in **512 / 1024 / 2048** lines instead of one unbounded button — the tail, where
the recent lines are — with a hard byte ceiling underneath so even the largest
choice stays under the wall, and a one-line notice when it trims. **Save stays
uncapped**: it writes a file, which is the right place for the whole thing. The
same cap covers every copy surface (the log firehose and each panel's copy) in
the React and ImGui viewers.

**`superlog login` — a door to super-log Cloud, and nothing else.** The free
bench had no way to reach the paid tier: a user who wanted more had no command
to type. This adds the one that is guessable — `superlog login` — and it is
deliberately the thinnest thing that could work: it prints a URL and hands it to
the operating system's browser opener, then exits. It makes **no network call of
its own** — no version check, no account probe, no telemetry — because the one
command whose whole claim is "opens a page" must be the counter-example to
phoning home; `strings` the tool and you find a URL it never connects to. The
enrolment ceremony, the token and every byte that actually leaves a machine live
in the separate, proprietary cloud package — the MIT tool carries no cloud code.
(Before this, `superlog login` was read as a filename by the tee entrypoint and
hung on stdin — the bug that surfaced the gap.) VERIFIED: tests/login.test.mjs
runs it, asserts the URL is shown and the command exits rather than hanging, and
guards that the door imports nothing that could reach the network.

**Fleet-scale, measured: ~217,000 events/second through one hub, none
dropped.** A real dev team runs hundreds of machines, and the honest question
is whether one bench hub can take them all at once. It can: a new reproducible
harness (bench/loadtest.mjs) simulates a 250-machine fleet — each box POSTing a
full ~600-fact versions inventory plus a stream of log events — and on one
developer machine the hub ingested **500,000 events in 2.3 seconds (~217k
events/s, 67 MB/s), dropped none**, and answered a level-filtered `/recent` in
**16 ms** while the flood was still arriving. This replaces the old README
caveat that the hub "has never been load-tested"; what still makes it unfit for
permanent production is the lack of auth and the in-memory ring, not the ingest
path. VERIFIED: run `HUB=… node bench/loadtest.mjs` against a throwaway hub and
read its `/healthz` (published, dropped) and the `/recent` timing it prints.

**superlog-versions: every version under the bench, diffed.** "It works on my
machine" is a version-skew report waiting to be written. This inventories a
machine's whole stack on `host.<name>.versions` — OS/kernel, compilers and
toolchains, language runtimes and the active version manager (nvm/pyenv),
databases, and every package the package manager knows (brew/dpkg/rpm) — as a
snapshot-and-diff stream like netstate/dns/ports: the full inventory rides
`fields.versions` as a DEBUG republish (carrying `versions`), and a CHANGE is
the event with `before`+`after` — a major bump or a vanished tool is WARN, a new
tool INFO. Each fact carries `category`, `tool`, `raw`, an orderable `version`
(or `unorderable:true`), `scheme`, `purl` where honest, `provenance`, `scope`
and an explicit `state` (present vs absent — never a missing tool reported as
zero). `--ssh` inventories a remote box with no node on it; `--check-conflicts`
downloads a known-bad list and matches it LOCALLY. It REPORTS, it never ADVISES
— "openssl changed", never "and that matters" — because EOL/CVE/known-bad
advice is a separate maintained thing, and a version list is a CVE roadmap, so
`host.*.versions` is a first-class `SUPER_LOG_NO_EGRESS` candidate. VERIFIED:
tests/versions.test.mjs drives a real hub with the probes mocked on PATH — the
inventory shape, a version bump surfacing as a WARN change with before+after, a
tool going absent, and the republish-vs-change distinction. macOS + Linux are
first-class; the package-manager sweep is brew/dpkg/rpm (Windows package
managers are not covered). Firmware (drones, FPGAs, USB, BIOS) is a separate
tailer landing in a later release.

**superlog-connections: the outbound side, and the port that hangs.** Ports
watches who is LISTENING; this watches who this box is TALKING TO — which local
process holds a connection to which remote endpoint, as a process → endpoint
tree on `fields.tree` (from `ss` on Linux, `lsof` on macOS), a periodic DEBUG
structural reading on `net.<host>.connections`. The edge that earns it: a socket
stuck in SYN-SENT across two polls is a WARN — the SYN went out and nothing came
back, so the port is filtered/dropped or the service is down, which is the exact
hang a dev burns an afternoon on (a refused port RSTs instantly and never hangs;
it is the *filtered* one that is pollable). Reaching it recovers (INFO); first
contact with a remote host is one INFO — the "is my app pointed at dev or prod"
answer. `--ssh` watches a remote box. VERIFIED: tests/connections.test.mjs
drives a real hub with ss/lsof mocked on PATH — the endpoint tree, a stuck
SYN-SENT firing WARN only after two checks (never on the first), recovery on
reach, and first-contact INFO. macOS + Linux are first-class.

**superlog-topology: the local network as a tree, and a route kept under
watch.** A flat log never shows the *shape* of a network. This publishes the
LAN as a tree on `net.<host>.topology` (this host, its gateway, the devices
under it) for a new Topology window in both viewers, and watches any `--to
<target>` route on `net.<host>.route.<target>`: per-hop RTT is a DEBUG reading,
but only the STABLE facts alarm — a target going unreachable (ERROR), a
sustained path-length change/reroute (WARN), a near-hop latency edge — while
the ECMP-noisy middle is charted, never diffed (naive continuous traceroute was
rejected before for exactly that noise). The ARP table only holds devices this
machine has talked to, so `--discover` ping-sweeps the /24 (opt-in). Addresses
carry a reverse-DNS name where one resolves; `--geo` labels public hops with
their AS/owning network (opt-in, via RIPE). Secure by default: it reads the
LOCAL net and reports to the LOCAL hub; the only off-machine lookups (`--geo`,
`--discover`) are opt-in, and it says the PATH is up, never that the SERVICE is
healthy. VERIFIED: tests/topology.test.mjs drives a real hub with the network
tools mocked on PATH (as tests/gpu.test.mjs does nvidia-smi) — the LAN tree, a
route's hops + per-hop RTT readings, and the unreachable ERROR firing once after
two checks. CI runs it on Ubuntu; the Windows job runs the tailer against the
runner's real arp/route. macOS + Linux are first-class; the Windows branch
(arp -a, route print, tracert) is written but unverified on a real box.

**Hub lifetime id (`epoch`), so a restart is detectable.** The hub's `seq` -
and `/recent`'s `id` cursor - reset to zero on restart, so a consumer holding a
cursor from a previous lifetime finds it above every new frame and reads the
whole stream as already-seen replay: connected, healthy, discarding everything,
silently. That dropped an uplink for five hours on this bench. The hub now mints
a random `epoch` per boot and reports it on `/healthz` and in every `/recent`
envelope; a cursor-holding consumer that sees a new epoch resets its cursor.
Documented in PROTOCOL.md as a contract every cursor-holder must honour. (The
`/ws` frame carries no epoch yet — that is a ts-moveables change; `/healthz` on
connect covers a `/ws`-only consumer meanwhile.) VERIFIED: tests/epoch.test.mjs
proves the epoch is present on both surfaces, they agree, it is stable within a
run, and two hub lifetimes never share one.

**search_history no longer reports a timed-out scan as a clean "no".** The
journal scan has a time budget, and it read the OLDEST files first - so a "since
45m" query against a 38 GB journal spent the whole budget on ancient files and
returned "0 matches" having read zero of the recent ones. A false "no" to "did
this ever happen?", which an agent then relayed as fact. Fixed three ways: files
are read NEWEST-first (almost every history query is recent); the result states
how much was covered ("scanned N of M files"); and a scan cut short before a
match is reported as INCOMPLETE - "this is NOT a no" - never formatted like a
definitive zero (only a COMPLETED scan may say "no matching events"). The budget
is now `SUPER_LOG_SCAN_MS`-tunable. VERIFIED: tests/history.test.mjs drives the
real MCP server over stdio against a synthetic journal - coverage reporting, a
recent match found, a completed no, and (with a 1ms budget) the incomplete-scan
message instead of a false zero.

**Egress control at the hub: a topic can be cut from rebroadcast.**
Composability is the hub's default — everything ingested goes out on `/ws`, so
hubs compose — but that default can now be taken back, because a stream can be
one that must exist on the bench and must never leave the machine.
`SUPER_LOG_NO_EGRESS` names the topics: an exact topic, a `prefix.*` glob
(`secrets.*` covers `secrets` and anything under `secrets.`), or a bare `*` for
the whole hub. A matching topic is **accepted (still `202`) but served to
nothing** — never broadcast on `/ws`, never returned by `/recent`, and because
it never enters the `/ws` replay ring, a reconnecting subscriber can't recover
it either. It is enforced in `superlogd` (MIT), not the SDKs, so no producer or
subscriber can override it, and the hub names the active cut on its console at
startup. HONEST LIMITATION, stated in the README, PROTOCOL and MCP guide too:
"served to nothing" is the *whole* claim — a cut topic is **not journaled
locally**, because super-log's own journal is itself a `/ws` subscriber, so a
cut topic reaches no journal. Hub-internal journaling is the scheduled
follow-up; until it lands, a cut topic is dropped, not persisted. VERIFIED:
tests/egress.test.mjs drives a real hub as a subprocess and proves, against a
no-policy control hub that DOES serve the same topic (so the test can see a
leak), that a cut topic appears on neither `/recent` nor `/ws`, holds across a
subscriber reconnect (no replay), and that `*` rebroadcasts nothing at all —
and, as the failing half of the pair, neutering the hub's gate makes exactly
those three assertions fail while the controls still pass. Full suite green
(node --test).

**Native Windows: a Winsock port of the SDK transports, and a Windows CI
job.** The C and C++ SDK transports were POSIX-sockets only (`<sys/socket.h>`,
`MSG_NOSIGNAL`), so they would not compile with MSVC. Added an `#ifdef _WIN32`
Winsock path to both: `superlog.h` and `transport.hpp` now use a socket
typedef, one-time `WSAStartup`, `send`/`recv`, `closesocket`, and (in the C
SDK) a `GetSystemTimeAsFileTime` shim for the timestamp; MSVC auto-links
`ws2_32` via a pragma and the vcpkg `[cpp]` config links it too. This makes
`vcpkg install super-log[cpp]` genuinely useful on Windows once a release
carries it. A new `windows-latest` CI job compiles both SDKs with MSVC against
ts-moveables from the vcpkg overlay port. The ts-moveables vcpkg port also
switched from a raw commit to the v1.1.1 release tag. VERIFIED: the POSIX build
(C and C++) still compiles + links on macOS after the edits; the Windows build
is verified by the new CI job on push (it can't be run from the macOS bench).

## 0.3.0 — 2026-09-07

**superlog-mavlink: a drone's telemetry on the bench.** ArduPilot and PX4
speak MAVLink, and the failures that end a flight - a battery past the
reserve, a lost GPS fix, an EKF failsafe, a link gone quiet - live in that
binary stream and nowhere a log tool reads, shown by a ground station for one
second before the next frame scrolls them away. superlog-mavlink binds the
UDP stream a GCS/SITL forwards (or replays a .tlog), decodes v1 and v2 frames
CRC-checked (CRC-16/MCRF4XX + per-message CRC_EXTRA), and keeps the bench
discipline: battery and satellites are DEBUG metric readings; a low battery
(--batt-warn/--batt-crit), a lost 3D fix, an EMERGENCY system status and a
link that stops heart-beating are edge-triggered WARN/ERROR with recovery;
mode and arm changes are one INFO; and the flight controller's own STATUSTEXT
rides through at its MAV_SEVERITY (an EKF failsafe arrives an ERROR because
the autopilot said so). One topic per sysid; no config, MAVLink is
self-describing. VERIFIED without a drone, honestly: tests/mavlink.test.mjs
hand-encodes real-CRC v1 and v2 frames and sends them over a real UDP socket
to a real hub - the battery WARN->ERROR->recovery crossings, the GPS edge, the
EMERGENCY-as-ERROR, STATUSTEXT severity mapping, a denied COMMAND_ACK, v1/v2
both, sysid topic separation, and that a bad-CRC frame produces ZERO events
(no phantom messages) - 9 checks green (node --test). README entry in all
three places, MCP guide.json stream (mavlink.<sysid>) and the drone-postflight
playbook, PROTOCOL row. Companion planning in the commercial signal-domains
doc; MAVLink was the recommended first pick and it is done.

**superlog-fix and FIX session logs: the quiet failure, made loud.** A FIX
session fails the way expensive things fail - silently. A rejected order, a
sequence gap, a session that logged out mid-day and stopped filling: each is
one line in an engine's message log, buried in a wall of heartbeats, and
nobody is tailing that file at the moment money is on the line. superlog-fix
follows QuickFIX / FIX8 message logs (SOH-delimited tag=value, one message
per line) by name (tail -F, so a logrotate can't end the stream) and turns
each message into a bench event with the discipline every watcher here keeps:
a Reject / BusinessMessageReject is ERROR with its reason (the Text field)
and the offending RefTagID; an ExecutionReport is INFO for a fill but ERROR
when it reports a rejected order (ExecType/OrdStatus 8); a Logout,
SequenceReset or ResendRequest is WARN; a Heartbeat is DEBUG. ClOrdID,
Symbol, Side, OrderQty, Price and OrdStatus ride as fields; the topic is
fix.<begin>-<sender>-<target>, derived from the message and never the
filename, so several sessions in one log separate cleanly. The tolerant
reader also accepts pipe / caret-A delimiters and a leading local-timestamp
prefix. **Credentials never reach the bench by construction**: a FIX Logon
carries a password in tag 554 (and sometimes 925/96), so the tailer emits an
allowlist of tags and never the raw message - the password cannot land in an
event or the journal. VERIFIED two ways: tests/fix.test.mjs drives FIX
messages (including a Logon bearing a password) through a real hub and asserts
the levelling, the rejected-fill-as-ERROR rule, session-topic derivation,
delimiter tolerance, one-event-per-message, and that the password reaches
ZERO events - 10 checks green (node --test); and separately run against the
user's own QuickFIX logs (FIX.4.4 LMAX and FIX.4.2, ~150K real messages),
where the real account password in a real Logon's tag 554 appeared in none of
the parsed events, a genuine rejected order surfaced as ERROR, and an unknown
MsgType decoded as INFO. README entry in all three places, MCP guide.json
stream (fix.<session>) and the fix-session-went-quiet playbook, PROTOCOL row.

**The .rpm joins the .deb (Lane F).** `packaging/rpm` (super-log.spec +
build-rpm.sh) builds an RPM inside a Fedora container - same payload as the
.deb: hub daemon, SDK headers, the zero-dependency tailers as commands, and
a systemd unit with the standard scriptlets. Two real bugs found and fixed
by actually building it: the hub links libatomic (gcc lowers some atomics to
out-of-line calls), so it's now a Build/Requires on the .rpm and a Depends
on the .deb (a latent runtime break on minimal images, closed on both); and
CMAKE_INSTALL_LIBDIR is pinned to `lib` so the header-only find_package
config lands where %files names it on Fedora's lib64 default.

**Packaging lanes and the README's story.** Three distribution channels
authored and verified: a Homebrew formula (`packaging/homebrew` — `brew
style` clean, builds the hub + tailers with a `brew services` block), a
`.deb` (`packaging/deb` — build-deb.sh VERIFIED building a valid package
in the Ubuntu Docker image, with systemd unit and maintainer scripts),
and a vcpkg port scoped to the standalone zero-dependency C SDK
(`packaging/vcpkg`; the C++ SDK waits on ts-moveables becoming a vcpkg
port, documented). The publish steps that need external accounts (npm
org, homebrew-tap repo, apt host) are handed off in `packaging/README.md`.
The main README gained an **Install** section (Homebrew/npm/apt/vcpkg
one-liners), a **"Collection is not analysis"** section framing the
security posture against the log4j lesson (logging outside the app,
content-as-data never evaluated, production-ships-nothing), and a
**super-log.com** section for the commercial analysis layer (real-time
LLM analysis of the consolidated stream, team features) — all built on
the same NDJSON wire, keeping collection and analysis cleanly separate.

**superlog-rpc and the RPC board: is the node endpoint healthy?** A chain
watcher, a gas checker, an oracle are only as alive as the RPC provider
behind them, and a provider fails quietly - errors, or worse, keeps
answering with a block height that stopped advancing. superlog-rpc polls
each endpoint on its own clock and turns health into an edge: block height
and latency per (chain, provider) as metric readings, DOWN (ERROR) after
two misses, STALLED (WARN) when the block freezes while the endpoint still
answers - the failure a naive up/down check misses entirely - recovery
announced. Four dialects behind one discipline, matching gas: evm
(eth_blockNumber), solana (getSlot), tron (getnowblock), bitcoin (Esplora
tip height). You run more than one provider per chain (a QuickNode and an
Alchemy) so one can die without taking you with it; both viewers carry an
RPC board with a row per endpoint - health, chain, provider, block,
latency, url, last-seen - so you see which one died. Config is rpc.json
(gitignored - RPC URLs carry provider keys).

Verified: live against public nodes (Ethereum 25.9M, Base 51.0M, Solana
slot 444.9M, Bitcoin 965834 - all four dialects), and in the suite against
stand-in nodes (`tests/rpc.test.mjs`) proving the block reading, a dead
endpoint going DOWN, and a frozen-but-answering endpoint going STALLED
with recovery.

**Tunnels: ngrok verified.** `--tunnel ngrok` on the alarm gateway is now
proven end-to-end (it was written-but-unverified): with Cloudflare's
tunnels down on the bench, ngrok carried an alarm fired at the public
ngrok URL from the internet through to the hub. Free-tier URLs rotate per
restart; API callers send the ngrok-skip-browser-warning header. zrok
remains the one unverified provider.

**Distribution: the local installer, and the packaging unblockers.**
`scripts/install.sh` is the one-command install: preflight (Node ≥18,
cmake, a C++ compiler — prints the one line to fix a gap and stops, never
installs a toolchain behind your back), build the hub and viewer, then run
`verify-sdks.sh` as the acceptance gate — a bench that builds but delivers
nothing is the exact failure this project prevents, so the install refuses
to call itself done without it. `--persist` installs the hub and the
default-on tailers as login services (launchd on macOS, systemd --user on
Linux, both generated from one list so they cannot drift) that start at
login and survive a reboot — the "who tails the tailers" answer.
`--uninstall` removes exactly what it wrote. Under it, two unblockers the
package managers need: the npm packages `@super-log/tailers` (all 40
tailers as commands) and `@super-log/mcp` are now publish-ready (public,
versioned, correct `files` — the MCP package was missing `guide.json`,
which it reads at runtime), and CMake grew guarded `install()`/export
rules (`-DSUPER_LOG_INSTALL=ON`) so `find_package(superlog)` works and
`cmake --install` lands the hub binary and SDK headers in a prefix.

Verified on this bench: both npm packages packed with `npm pack` and
installed from the tarball into a clean project — an installed
`superlog-otlp` delivered to the real hub and the installed MCP server
served its guide over stdio; the CMake install to a temp prefix, a
downstream `find_package(superlog)` project compiling against
`superlog::cpp` (ts-moveables pulled transitively); the installer's
preflight, build plan and login-service writers, with the generated
launchd plist validated by `plutil`. Written but unverified: a full
`./scripts/install.sh --persist` run end-to-end (it rebuilds and installs
system services, left for a fresh machine rather than run against the live
bench); actual npm publish and the Homebrew/apt/vcpkg lanes (need the
npm org and tap repo created — see the plan).

**superlog-otlp: the OpenTelemetry inlet** — anything OTel-instrumented
joins the bench with no new SDK, just one exporter stanza pointed at
127.0.0.1:4318 (the standard OTLP/HTTP port, so zero endpoint config).
POST /v1/logs (first-class), /v1/metrics and /v1/traces, in both
OTLP/JSON and OTLP/protobuf - the protobuf path is a hand-rolled bounded
decoder (varint + length-delimited walking, unknown fields skipped, hard
caps on payload/nesting/string length, content never evaluated) rather
than a protobuf dependency in a repo whose whole point is not having one,
because most SDKs default to http/protobuf and JSON-only would gut the
value. severityNumber maps to bench levels (1-4 TRACE ... 21-24
CRITICAL, severityText the fallback, absent INFO); resource service.name
becomes the otlp.<service> topic; log attributes become fields with size
caps and droppedAttributesCount surfaced. The detail that earns it:
trace_id becomes the event's `trace`, so an OTel span and a withTrace()
line share one id and /recent?trace= returns both. Metrics: gauge and
sum points are DEBUG metric readings, histograms summarized to count and
sum (never invented percentiles). Spans are trace-carrying DEBUG events -
an inlet, not a span store. Correct empty-message success responses so
exporters never retry; malformed 400, oversized 413, never a crash. This
is the INLET; the README's future-directions forwarder (bench -> a
collector) stays a separate, later thing.

Verified against a real hub as subprocesses (`tests/otlp.test.mjs`): the
full severity table, topic sanitization, trace propagation, metric
mapping and histogram summarizing over OTLP/JSON, the oversize/malformed
rejections, both success-response shapes, AND OTLP/protobuf payloads
HAND-ENCODED byte by byte in the test - so the bounded decoder is proven
without adding a dependency (a log record with trace/span/attributes and
a nanosecond timestamp, a gauge, and a histogram all decoded correctly).
Written but unverified: a real OTel SDK exporter driven end-to-end - no
OTel toolchain is on this bench, so that leg is left for the first bench
that has one, per the house habit.

**superlog-gas: Solana, Tron and Bitcoin join the fund-now discipline** —
the gas watcher grew three wire dialects behind the one threshold
machinery (a chain entry's `kind` picks it; EVM stays the default and
untouched). Solana JSON-RPC: native SOL via getBalance, SPL tokens via
getTokenAccountsByOwner with several token accounts for one mint summed.
TronGrid-style REST: native TRX, and TRC-20 (USDT included) via
triggerconstantcontract with the base58 alphabet hand-rolled in twenty
lines - one dependency for one alphabet is not a bargain; an account
Tron has never seen reads as zero, honestly, because unactivated pays
for gas exactly as badly as empty. Bitcoin: any Esplora-style REST
(mempool.space default, blockstream.info or your own electrs), funded
minus spent. Public defaults for all three, overridable per chain or
bench-wide (SOLANA_RPC_URL, TRON_API_URL/_KEY, BITCOIN_API_URL).

Verified twice over: live against the real chains (the Bitcoin genesis
address at 57.43 BTC, a Solana mint authority's SOL, a Tron whale's TRX
and 1.9B TRC-20 USDT through the base58 path), and in the suite against
stand-in nodes speaking all three dialects (`tests/gas.test.mjs`) -
readings, decimals, SPL summing, and the CRITICAL/WARN edges all
asserted.

**superlog-starlink: the dish, watched** — Starlink's dish speaks gRPC on
its LAN address with server reflection, and grpcurl carries the wire (the
same bargain curl, psql and gh make elsewhere). Readings each poll: pop
latency, drop rate, up/down throughput, obstruction fraction, GPS sats,
uptime. Edges with recovery: every alert flag (thermal throttle, motors
stuck...), currently-obstructed, dish-unreachable after two misses;
firmware updates and reboots get one INFO each. Paired with netstate's
gateway watch, "the dish is down", "the router is down" and "the path is
degraded" finally separate. Rolling our own gRPC was weighed on request
(a unary call over libcurl or node:http2 is ~150 lines) and declined for
now: the transport is easy, but hand-decoding the deep get_status
protobuf is the real weight and it drifts across firmware — reflection
heals what baked field numbers cannot. The narrow client remains the
road if the grpcurl dependency ever chafes.

Verified against the real dish on this bench: reflection-described
schema (get_status = 1004, dish_get_status = 2004), live readings on a
real hub (19ms pop latency, obstruction fraction, 16 GPS sats), the
active-alert baseline honestly listed, and the absent-stays-absent rule
proven in production: the dish omitted pop_ping_drop_rate and no zero
was invented (`tests/starlink.test.mjs`, skipped where no dish answers).

**superlog-prs and the PRs board: silence on a pull request is now an
alarm** — born from a real failure: a reviewer requested changes, the
request sat unanswered for 51 days, and the PR was closed as stale.
Nobody rejected it; it aged out, invisibly. superlog-prs watches every
open PR by your configured GitHub logins anywhere on GitHub (your PR in
someone else's repo - the case that actually bit), open PRs on repos you
tend, and your recently closed ones; `gh` carries the wire, auth
included. Whose move it is comes from the record - the last non-bot word
- so replying without addressing flips it honestly. One DEBUG row per PR
per poll keeps the viewers' PRs board current (sorted ours-and-oldest
first: the sort order is the to-do list); crossings are edges - WARN at
--warn-days (default 3), ERROR at 3x, recovery on reply - and each
crossing ALSO fires the alarm gateway with dedup key pr:<repo>#<n>, so a
week of nagging is one alarm with a repeat count and a desktop
notification, recovery closing the loop. Closed without merge is ERROR:
that is what "closed as stale" looks like from outside.

Verified live on the day it was built: the first pass found a SECOND PR
in the same reviewer's org waiting on us 48 days - same pattern, still
open, still savable - and fired ERROR through the gateway to the blotter
and desktop. The watcher paid for itself before it was committed.

**The agents blotter: who is working the bench, and on which LLM** — a
new window in both viewers (View → Agents) with one row per agent: name,
the LLM it runs on, latest status, last seen. Three kinds feed it, one
topic family (`agent.<name>`). LISTENING: the MCP server announces every
consumer from its own initialize handshake, so agents appear the moment
they connect, no cooperation needed. REQUESTING: each tool call as a
DEBUG event. REPORTING: the new `agent_report` MCP tool (or one POST) -
llm, status, task, percent, and `interval_s`, the cadence the agent
promises; report every 15 minutes by default plus on events, which is
how an 8-hour job stays visible. The freshness light is held to each
agent's OWN promise - green inside 2x, late, then silent - so an agent
that broke its word looks like it. This is the one deliberate write the
otherwise read-only MCP server performs, and it can land only on
`agent.*` topics; the README's read-only posture says so plainly.
Identity fields are sticky in the viewers: a requesting DEBUG does not
erase who an agent is.

Verified over real stdio JSON-RPC against a real hub
(`tests/agents.test.mjs`): the handshake alone landing a listening
agent, a tool call landing a requesting event, and agent_report landing
with `llm: claude-fable-5`, pct and cadence intact.

**superlog-usb and the Devices window: is the phone connected?** — the
question every device developer asks a terminal ("adb can't see it",
"Xcode lost the phone") now has a window. superlog-usb watches the USB
device tree — the IORegistry's USB plane on macOS, because
system_profiler's USB reporter returns nothing at all on some builds
(this bench's included) while ioreg always answers; `lsusb` flat on
Linux — publishing hotplug as snapshot-diffed INFO events and the whole
normalized tree on every change. Both viewers grew a Devices window
(View → Devices) rendering every host's tree live, with **handsets
headlined**: recognised by name, remembered for the session, shown
`connected` green or `UNPLUGGED Ns ago` amber — absence as visible as
presence. Plugging a phone in redraws within one 5s poll through the
normal hub/WebSocket path; a refresh button pokes the local tailer
(loopback POST :7338/poll) to measure now. The demo starts it
unconditionally on macOS.

**Viewers: environment and clocks in the menu bar, viewer/config.json** —
both viewers now carry a right-aligned strip: where you are (the
environment label, auto-detected — the machine's hostname for the native
viewer, the hub's host for the browser one) and when — local, UTC, and
optionally TAI, configured in `viewer/config.json` (shared between the
viewers like menu.json; TAI is UTC + tai_offset_s, 37 until the next
leap second, which is the config's problem to update, not the code's to
guess).

Verified on this bench: the real tree captured and parsed (14 devices,
an actual iPhone among them, headlined connected), the tree event
landing on a real hub (`tests/usb.test.mjs`), and the clock strip in
both viewers. Written but unverified: the Linux lsusb path beyond CI's
--once exercise, and hotplug diffing (needs a hand plugging things in -
live-verified informally, not by test).

**Viewers: the servers board** — a new window in both viewers (View →
Servers), answering "is that box fine" without opening a log. Every event
carries `origin.device`, so the hub's traffic IS the server list: one row
per machine with a recency light (`up` under 2 minutes, `quiet` under 10,
`silent` beyond), last seen, and the loudest level of the last minute -
mechanism-agnostic by design, because a vitals reading, a ping metric and
an app's own SDK all count as the machine speaking. Silence renders grey,
deliberately not "down": the board lacks the evidence for that verdict,
and the footer says which tool has it (a `silence` rule in alerts.json).
No probes, no configuration - a machine joins the board by logging once.

**superlog-netstate: the network's state, watched; changes, announced** —
half of "everything just broke" on a bench is the network moving
underneath the developer, silently. Now it says so, once per change:
interface addresses (DHCP renumber is WARN — every held connection just
died), the default gateway, the Wi-Fi SSID, VPN tunnels up/down, the DNS
resolver set (captive portals and filtering resolvers live here — this
bench lost a live debugging round to one), and the ARP neighbourhood with
judgment: a new LAN device is one INFO at first sight, cache expiry is
silence, and the gateway's MAC changing is ERROR because that is a router
swap or an ARP-spoofing MITM. `--ping` targets (the gateway rides free)
publish RTT/loss as metric readings with edge-triggered degradation — and
at the crossing, ONE traceroute runs and lands beside the alarm on the
same `trace`, so the alarm arrives carrying its own diagnosis; a healthy
path follows on recovery for comparison. Continuous traceroute was
rejected on purpose: ECMP makes hop lists differ legitimately per flow,
and diffing them teaches muting. The demo starts it unconditionally on
macOS, beside power and sys.

**superlog-dns --asn: the BGP question a bench can honestly ask** — a
laptop has no BGP view, but RIPEstat does, and the one question that
matters about your names is answerable: which AS originates the prefix
your A records live in. The origin changing or the prefix vanishing is
CRITICAL — from outside, that is what a hijack looks like, and it is
otherwise invisible until customers phone. Polled politely (default
300s). Local BGP daemons are out of scope on purpose; a router's own
session events already have a road in via the syslog socket tailer.

Verified on this bench: the real inventory (interfaces, gateway,
resolvers, ARP) and the full degradation story — TEST-NET-1 pinged to a
100%-loss ERROR edge with its traceroute landing on the same trace —
against a real hub (`tests/netstate.test.mjs`); origin-AS live against
RIPEstat (the bench's production domain resolves under its expected
origin AS).
Written but unverified: the Linux collectors (`ip -j`, `ip neigh`,
resolv.conf) beyond CI's `--once` exercise, and Wi-Fi SSID on Linux
(`iwgetid`).

**superlog-sql: SQL gets a voice** — SQL runs inside an engine and cannot
POST, so the engines are met where they live. Postgres: the tailer holds
`LISTEN <channel>` open and any trigger, stored procedure or batch job
logs to the bench with one built-in statement — `NOTIFY superlog,
'{"level":"ERROR","msg":"..."}'` — no extensions, no privileges beyond
NOTIFY; JSON payloads carry level/msg/fields, plain text arrives INFO
verbatim, and the watch is only claimed after a sentinel row proves the
LISTEN is committed (claiming earlier is a race: postgres does not queue
notifications for future listeners). psql carries the wire, the shell
SDK's curl bargain again. SQLite: the database *file* watched from
outside the process — the header's own change counter (offset 24), page
count and `-wal` growth, read without taking a lock — because in-process
code already has a language SDK and the outside observer was the missing
piece. Both engines poll `--query "name=SELECT ..."` into metric
readings, a failing query being ONE WARN until recovery.

**C#, Zig, and one object file for everything else** — the C# SDK
(`sdk/csharp/SuperLog.cs`) is BCL-only — `HttpClient` and
`System.Text.Json` — one file into any console app, ASP.NET service,
Unity profile or Xbox Dev Mode build; `SUPERLOG_MODE` with no default,
production inert. Zig gets no SDK because it needs none: `@cImport` reads
`sdk/c/superlog.h` directly. That exposed a general truth, so the C SDK
grew `SUPERLOG_API` — static by default (header-only consumers see no
change), external with `-DSUPERLOG_API=`, so ONE compiled object exports
the SDK to any language with a C FFI.

Verified on this bench: Postgres NOTIFY (real server via initdb/pg_ctl,
JSON and plain payloads) and SQLite change detection with polled metrics
(`tests/sql.test.mjs`, real engines, nothing mocked); the C#, Zig, C and
COBOL clocks all delivering to a real hub (`verify-sdks.sh` — 6 ok
including regression checks after the SUPERLOG_API change). CI runs
csharp (dotnet is on the runner) and lists zig honestly as a skip where
absent.

**Perl, Lua and COBOL join the bench** — three more producers, three
different bargains, all house rules kept. **Perl** (`sdk/perl/SuperLog.pm`)
is core modules only — `HTTP::Tiny` has shipped with Perl since 5.14 and
`JSON::PP` beside it — for the glue scripts and cron jobs that run half
the world; `SUPERLOG_MODE` with no default, production an inert shell.
**Lua** (`sdk/lua/superlog.lua`, any 5.1+, PUC or LuaJIT) makes the same
honest curl bargain the shell SDK makes, because Lua never grew sockets;
hand-rolled JSON escaping, same mode contract. **COBOL** deliberately gets
no SDK: GnuCOBOL `CALL`s C by symbol, so `demo/cobol/shim.c` (~20 lines)
exports the header-only C SDK and the oldest business language on the
bench inherits it whole — including the provably-compiled-out production
story, `strings`-check included.

Verified on this bench: all three clocks delivering to a real hub
(`scripts/verify-sdks.sh perl lua cobol` - 3 ok), production mode running
inert for Perl and Lua, and the production COBOL binary containing zero
hub URL/route strings while the development build contains them. CI runs
all three on Ubuntu (perl is on the runner; lua5.4 and gnucobol are
installed alongside gfortran/ocaml).

**Viewers: production and development split, one menu.json** — both
viewers separate the two webhook audiences into their own panels: **alarms
(production)** is the sparse blotter with the alarm path beneath it (test
button, per-step detail, the gateway door and watch-only routes), and
**webhooks (development)** is the endpoint factory plus a live feed of
every captured delivery with payload, signature verdict and relay status —
both are webhooks, but one is an incident surface and one is a development
tool, and a screen that mixes them teaches the eye to skim past alarms.
Both viewers render the same menu bar from `viewer/menu.json` (asoOne's
schema: key/label/action/attributes/children, CHECKBOX seeded by
`checked`) with View toggles per window — a window nobody can find may as
well not exist, and the earlier separate routes window spent its life
buried under the alarms window. Every route row gained a **ping** button
(`POST /ping/<name>`, loopback): the same watchdog measurement on the same
books, just now instead of next interval. The GitHub HMAC scheme
(`x-hub-signature-256`) verifies beside Stripe's, and the MCP server
gained `list_webhooks` so an agent can find the URL to hand a webhook
sender without asking a human.

Verified: both HMAC schemes and the relay pass-through against a real hub
(`tests/alarm.test.mjs`); live on this bench, through real public tunnels:
two Stripe-signed events `verified` at INFO, a tampered one `FAILED` at
WARN, a GitHub-signed payload `verified`, `/ping` measuring a route on
demand, and `list_webhooks` answering over real stdio JSON-RPC. The React
build and the ImGui build both compile clean; menu fallback (baked-in copy
when menu.json is missing) is written but untested.

**superlog-alarm: webhook testing (Stripe-grade)** — capture endpoints grew
into a webhook development tool. The `wh.<name>` body cap rose from 4KB to
32KB (a real Stripe invoice event runs 5–15KB; a tester that truncates the
payload is not a tester). With a signing secret on the endpoint
(`"secret":"whsec_..."` in the manifest, or `STRIPE_WEBHOOK_SECRET`) the
Stripe signature scheme is verified on arrival — `fields.sig` says
`verified` or `FAILED` (WARN), stale timestamps are flagged as possible
replays, and no secret means the field stays absent, never a fake verdict.
A `relay` endpoint (`"relay":5000` or a full URL) additionally hands each
delivery to a local handler and returns the handler's real response to the
sender — `stripe listen --forward-to`, except every delivery, signature
verdict and handler status land on the bench; a handler that is down is
`relay unreachable` at WARN, the exact finding the endpoint exists to
produce. `"local": true` skips the tunnel when the /hook route itself is
the endpoint (bench-local tests, your own reverse proxy).

Verified against a real hub with a stand-in handler
(`tests/alarm.test.mjs`): a correctly signed delivery reads
`sig: verified` at INFO with the payload intact, a tampered one reads
`FAILED` at WARN, and a relayed delivery hands the sender the handler's
own 201 and path while the bench records `relay_status: 201`. Written but
unverified by tests: relay through a real public tunnel (the suite uses
`local` endpoints to keep cloudflared out of CI; the public capture path
itself is live-verified on this bench).

**superlog-alarm: every route tested, endpoints from a manifest** — the
selftest now walks the whole roster, not just the flagship tunnel: one
verdict per watched route, in parallel, where "tested" means what the route
is for — a capture endpoint passes only when a probe POSTed through its
public URL lands back on the hub as a `wh.<name>` event, a forwarded port
answering 502 reports "tunnel up, your service is not", and a watch-only
URL passes on any HTTP answer. `--provision endpoints.json` (or
`SUPER_LOG_PROVISION`) applies a declarative manifest of many endpoints —
`{"name":"stripe"}` capture, `{"name":"webapp","port":5173}` forward,
`{"name":"partner","url":"https://…"}` watch-only, `interval_s` per entry —
re-applied as the file changes, with removals torn down (only names the
file created; the button's endpoints are not the file's to kill). A
route deleted from the roster now also stops its ping clock (the loop
checks it still owns its map entry), and the viewers' route deletion was
extracted into one `deleteEndpoint` shared with the manifest. Route checks
share the flagship's DNS patience (four attempts, three seconds apart) —
a route provisioned moments ago failed its verdict on this bench purely
because its tunnel name had not reached 1.1.1.1 yet, and a route must not
be reported dead for being young.

Verified: per-route selftest verdicts (env-declared and manifest-declared
routes), manifest apply at startup, and declarative removal sparing
env-declared routes, all against a real hub (`tests/alarm.test.mjs`);
capture-probe round-trip and forward-502 diagnosis exercised live through
real cloudflared quick tunnels on this bench. Written but unverified by
tests: the manifest's forward/capture entries spawning real tunnels (the
suite uses watch-only entries to keep cloudflared out of CI).

**superlog-power** — CPU package watts, thermal pressure, SMC fan RPM and
CPU/GPU die temperatures, aggregate CPU as a single number, and the top
energy consumers attached to every sample (topic `power.<host>`, macOS,
Intel and Apple Silicon plist dialects both handled). Written after this
machine sat at 1258% aggregate CPU — eleven saturated cores, one VS Code
extension — until the fans said so, and crashed repeatedly under runaway
draw. `powermetrics` needs root and the tailer never prompts:
`scripts/install-power-tailer.sh` installs a sudoers entry pinned to one
root-owned wrapper rather than to powermetrics itself, whose `-o` flag
would turn a wildcarded rule into a root file write. Without root it
degrades honestly — thermals, aggregate CPU and top processes still flow,
each reading marked `power_unavailable: not root`. `--out` writes a local
sidecar with superlog-journal's rotation and retention, for the samples a
crash would otherwise take with it. The demo starts it **unconditionally on
macOS**.

Verified: degraded mode live against a real hub; both plist dialects, the
explicit-degradation contract and the no-orphan SIGTERM shutdown against
stand-ins (`tests/power.test.mjs`). The sudoers path needs a root prompt
this bench could not answer unattended — run the installer once, then
`npm run power -- --once` and compare against a hand-run
`sudo powermetrics --samplers cpu_power -n 1`.

**superlog-dl** — a download in flight as `metric` events: percent, bytes
and rate (topic `dl.<host>.<label>`), a stall as an edge-triggered WARN
hours before the tool's own patience runs out, and one verdict at the end.
A transparent wrapper in superlog-build's mould — output, stdin and exit
status untouched — that reads tqdm/hf, curl's meter, wget, or a bare NN%;
`--watch` sums the destination file or directory instead, which is the
honest aggregate for a many-shard Hugging Face pull and works even when a
piped tool mutes its bar (superlog-tee cannot do this job: bars are
\r-rewritten, not line-oriented). A stall escalates: no movement for
`--stall` seconds is one WARN, three times that is one ERROR — a download
at 0.0MB/s that long is dead, not slow. Verified against stand-in bars
(`tests/dl.test.mjs`) and live against a real 25MB curl transfer and a
100GB fetch on a second machine, where the escalation's first catch was
real: a watcher pointed at a path the fetch had moved away from.

**Engine and content-tool logs.** The app catalog now knows **Unity**
(`Editor.log`, with a format that levels the C# compiler's diagnostics and
thrown exceptions while a folder named "Exceptions" stays INFO) and
**Unreal Engine** (per-project editor logs, levelled by Unreal's own
verbosity words with the `LogCategory` kept in the message; rotated
`-backup-` copies excluded so they do not each hold a dormant tail).
Catalog patterns may now live under `{home}` and carry directory-level
globs — Unreal keeps one log directory per project, so the only honest
default path has a star in the middle. Blender and AutoCAD get one-line
recipes rather than false promises: Blender logs to stdout (pipe it
through `superlog`), AutoCAD writes a file only when `LOGFILEMODE` says
so. Verified against the real Unity and Unreal logs on this machine
(`superlog-tail apps` finds 13 of them); parsing under
`tests/engines.test.mjs`.

**Alarms, both directions, with somewhere to go.** Shaped by a real
4.7-day outage that was detected in 600 seconds and ignored for 113
re-fires. Outbound: `superlog-alert` gains a fourth rule shape — `combo`
fires when several conditions all land inside one window, the correlation
no single filter can say — and every human-facing channel now lives in
one registry (`notify.mjs`): console, desktop, webhook, command today,
Telegram / Twilio SMS / WhatsApp / email as config-gated entries
(`--channels` prints the roster and what each missing channel needs).
Inbound: `superlog-alarm` is production's door — a token-guarded webhook
through a Cloudflare tunnel (quick tunnel zero-config; a NAMED tunnel
auto-provisioned via the API, falling back loudly with the exact missing
permission when DNS edit rights are absent; ngrok and zrok as alternates)
— with dedup keys and repeat counts, recovery events, renotify windows,
and per-checker heartbeats that raise `monitor_dead:<name>` CRITICAL when
a watcher goes silent. Both viewers gain an **alarm blotter** — sparse,
one row per key, repeats counted, recovery greyed not erased — and a
**test-alarm button** driving the gateway's `/selftest`: hub, tunnel, a
real internet round-trip through the public URL (with a DoH + SNI
fallback that diagnoses "your resolver filters the tunnel name;
production's does not"), and the channel roster. Verified live end to
end: a real Cloudflare quick tunnel, repeats 1→3 on one key, recovery
with fired-count, monitor_dead firing and recovering, the desktop
notification arriving on a real human, and `tests/alarm.test.mjs` +
`tests/alert.test.mjs`. The ImGui blotter's first button-press found a
recursive mutex lock; fixed, snapshot-then-render now.

**Lean 4, both halves.** An SDK for the programs (`sdk/lean/Superlog.lean`:
core IO plus `curl` — Lean grew a kernel before it grew sockets — mode
from `SUPERLOG_MODE` with no default, verified live), and the build story
for the jobs that run all night: `superlog-build` now reads lake's
severity-first diagnostics (`error: File.lean:2:20: ...`) with their
`file:line`, and turns `[n/m]` progress — lake's, ninja's, and make's
`[ 47%]` alike — into DEBUG readings carrying a `build.progress_pct`
metric, so a six-hour mathlib build charts like a download instead of
spamming INFO all afternoon. Fixtures captured from a real Lean 4.33
lake build; the clean-build test now asserts the metric.

**Plain C.** One stb-style header (`sdk/c/superlog.h`), C99 plus POSIX
sockets, zero allocation — the caller owns the `superlog_t` and the batch
buffer lives inside it. The same compile-time discipline as the C++
header: `SUPERLOG_DEVELOPMENT` xor `SUPERLOG_PRODUCTION`, neither or both
refuses with `#error`, and a production build contains NO wire code at
all — `strings` the binary for `/ingest/` and find nothing, which turns
"logging is off in production" from a belief into a provable property of
the artefact. Verified live (`demo/c/clock.c` under `-Wall -Wextra`),
plus the proof itself: the dev binary carries the ingest string, the
production binary does not, and both misdeclared modes refuse to compile.

**Four more languages: Ruby (and Rails), OCaml, Haskell, Scala.** Ruby
joins the dependency-free SDKs — stdlib only, with a drop-in `::Logger`
adapter that makes the Rails story one `config.logger` assignment. OCaml
speaks the wire over the Unix library and nothing else, mode from
`SUPERLOG_MODE` with no default; Haskell uses GHC's boot libraries plus
`curl` (the shell producer's honest bargain), mode compiled in via
`-DDEVELOPMENT`/`-DPRODUCTION` where neither-or-both refuses to compile.
Scala needs no SDK at all and the demo proves it: the Java client, one
import, zero glue — the Kotlin story (Scala ≥ 3.5 retired the classic
runner, so `demo/scala/run.sh` launches the compiled clock with plain
java plus the Scala runtime jars). All four clocks are wired into the
demo launcher, `verify-sdks.sh` and `npm run demo:<lang>`. **All four
verified live against the hub** — every clock's ticks, staged pricing
error and metrics arrived, from the real compilers on this bench.

**superlog-gas** — operational key balances with the alarm built in
(topic `gas.<chain>`): the keeper or oracle that runs out of gas stops a
production system as surely as a crashed server, and fails politely.
Per-chain, per-key config (gitignored — a labelled key list is a map for
an attacker even when every address is public); native coin via
eth_getBalance or ERC-20 via a bare balanceOf call, one JSON-RPC batch
per chain per poll. Below `crit` is CRITICAL said once, below `warn` WARN
once, refunding announced. Verified against a stand-in RPC
(`tests/gas.test.mjs`) and live against arbitrum, where the first real
poll correctly fired CRITICAL on a drained oracle key.

**superlog-sys** — the machine's own life events, macOS (topic
`sys.<host>`, started unconditionally by the demo beside `power`): crash
reports and kernel panics parsed out of DiagnosticReports the moment they
land — and from the recent past at startup, because a crash writes its
report *before* the reboot that restarts the watcher; the previous
shutdown cause once per boot, translated and ERROR when unclean; volume
mounts, unmounts and renames via one long-lived `diskutil activity` child
(a rename moves every path on the volume, which is how a 100GB write died
on this bench recorded by nothing); and sleep/wake. First live run on the
machine it was written on surfaced an unclean shutdown (cause -108) and 38
crashes from the preceding 72 hours that nobody had read. Verified live
and against synthetic reports (`tests/sys.test.mjs`); the Linux
counterpart is listed under Future directions.

**Link failures are errors now.** GNU ld's `undefined reference` and
`multiple definition` verdicts carry no severity word, so they landed as
INFO — a failed link nobody sees, on the tool whose whole job is
preventing exactly that. They, `/usr/bin/ld:`-prefixed lines, `ld.lld`,
`collect2`, Apple's `duplicate symbol`, and the driver's own
`clang:/gcc: error:` (often the only error line a failed macOS link
prints) are all ERROR, with `file:line` where the linker gives one.
Fixture-tested for both GNU and Apple shapes.

**The bench documents itself to agents.** A seventh MCP tool,
`stream_guide`, serves detailed per-capability documentation — what each
topic's metrics and levels mean and the gotchas — from
`sdk/js/packages/mcp/guide.json`, whose playbooks (triage,
follow-a-trace, silent-stream, power-incident, watch-a-download) are also
served as native MCP prompts. House rule, now in CLAUDE.md: every logging
capability ships a detailed README entry AND a detailed guide entry.
Verified over real stdio JSON-RPC.

**Real-time file diffs.** `superlog-watch --diff` answers "which LINES"
rather than "which file": one event per hunk with the removed and added
lines together, every hunk of one save sharing a `trace` with its
"modified" anchor, so `/recent?trace=` returns the whole edit as one
story. Idempotent by content hash — a rewrite that changes no bytes (an
editor's touch, an atomic re-save) publishes nothing at all, which a bare
mtime watcher cannot promise. The diff is patience-flavoured (unique-line
anchors, so a moved brace does not smear an edit across the file), held
snapshots are bounded (`--diff-max` per file, `--diff-budget` overall),
and binaries or oversized files are tracked by hash alone and say so.
Verified under `tests/watch.test.mjs` against a real hub.

**superlog-bridge** — relay another hub's whole feed into this one,
verbatim: same topics, same events, so nothing downstream can tell a
bridged stream from a local one. `--ssh` tunnels to the remote hub's
loopback port, so neither hub ever listens on the network — the same
posture as superlog-fleet. One direction only; bridging two hubs at each
other is a feedback loop. Verified live: an event published into a second
Mac's loopback hub arrived on this bench over the tunnel, byte for byte.

## v0.1.0 — first public release

**2026-08-29**

One hub for every log stream on a development bench. Nine dependency-free
SDKs, twenty-odd tailers that need no application changes at all, two
viewers, a journal with search and replay, and MCP tools so an agent reads
the same bench you are looking at.

Nought-point-one on purpose. The [wire protocol](docs/PROTOCOL.md) is
settled and documented; the surfaces around it are young and some will move.

### What is here

**Nine SDKs, no dependencies in any of them.** C++ (a spdlog sink and a
native `SN_LOG` one), Rust with an optional `tracing` layer, Python plugging
into stdlib `logging`, Go with a `log/slog` handler, Java and Kotlin through
`java.util.logging`, Swift with a `@TaskLocal` trace, Fortran over raw POSIX
sockets, a POSIX `sh` producer needing only `curl` and `awk`, and one JS
client for Node, the browser and React Native.

Five of them hook the logging framework the language already has, so
everything a program *already* logs arrives without a call site changing.

**Twenty-odd tailers that need no application changes at all.** OS logs on
macOS, Linux and Windows; ~20 known services; Docker; any host over ssh; an
HTTP/S logging proxy; WebSocket frames; a syslog and raw TCP/UDP inlet; DNS
records with TLS expiry; listening ports with their processes; host vitals;
builds with their compiler diagnostics; sanitizer and valgrind findings
captured whole; git and GitHub Actions; filesystem changes; serial consoles;
ROS 2; blockchain addresses; GPU telemetry; and `tee` for anything else that
prints.

**Hosted services.** Cloudflare Workers through `wrangler tail` — one trace
per invocation, its console lines, its exceptions, and the failures that log
nothing at all, like an isolate killed for exceeding CPU. Stripe events
across several accounts, **redacted to an allowlist** because a failed
payment carries a customer record rather than log data.

**Two viewers**, a journal with search and replay, `GET /recent` for scripts,
six MCP tools for agents, and edge-triggered alerts.

### Verified on real hardware and services

The hub; both C++ paths; Rust, Python, Go, Java, Swift, Fortran and the shell
producer all delivering live. The JS client in a real Expo app on simulators,
an Android handset, a browser and Node. Both viewers. macOS unified log and
journald. ssh streaming from cloud hosts and a four-server fleet. Ethereum
mainnet. Search and replay over a 1 GB journal. Correlation across tiers.
Sanitizer and valgrind capture against real ASan, TSan, UBSan and valgrind
output. Vivado and Quartus diagnostics. ROS 2 Jazzy. Syslog from real
datagrams. Metal GPU work on an AMD card. A 20-minute Binance soak that found
a real memory problem and confirmed it was not a leak.

CI builds from a clean checkout on Linux under gcc and clang and on **macOS
arm64**; runs **ThreadSanitizer on Linux**, where macOS's is broken at the
runtime level; builds the hub with **no submodules at all**; and runs the
shell producer inside **Alpine** with busybox `ash`, busybox `awk` and no GNU
`date`.

### Written but not verified

Treat these as bring-up, not regression:

- **CUDA** — no NVIDIA GPU on the machine it was written on
- **Windows** event logs
- **iOS hardware** (the simulator is verified)
- **Kotlin** — no `kotlinc` available
- **Serial** against a real board at a real baud rate (a pty is verified)
- **WebGL context loss** — needs a browser; the rest of `patchWebGL` is tested
- **gRPC over TLS** and against a real client library

### Security

No authentication, deliberately. The reasoning, what was rejected and why,
and the questions still open are in [docs/DECISIONS.md](docs/DECISIONS.md).

The hub binds **loopback**; opening it is something you type, and it warns
when it is open. The bar is to be no less safe than the logs a developer
already has, and never more dangerous than them — bound to loopback the OS is
the authentication, and it is the same OS already guarding your log files.

### Known wart

`SUPER_LOG_PORT` means the *listen* port to the hub and the *target* port to
a client. Harmless when they coincide, which is usually. Prefer
`SUPER_LOG_URL` in clients; it is what most of the SDKs read natively and has
no such ambiguity.
