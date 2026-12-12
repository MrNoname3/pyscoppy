# Orientation for AI agents working in this repo

<<<<<<< before updating
This is a host-side driver for a **Scoppy** USB oscilloscope (a Raspberry Pi Pico,
here on an FHDM FScope-500K analog board). Its whole point is **shared use**: one
daemon owns the single serial connection and relays the live stream + control over
a local Unix socket, so a **human (in a browser GUI) and you (an AI agent) drive
the same scope at once** and stay in sync. Read this first; read
[PROTOCOL.md](PROTOCOL.md) if you touch the wire protocol.
=======
The rules for working on this repository. Reply in the language the user
writes in; everything written into the repository is in English. The shared
rules come first; this repository's own rules, and what to read for a task,
follow below the line that closes them. [README.md](README.md) is the map of
the repository.
>>>>>>> after updating

## Working with a human, live

<<<<<<< before updating
The usual setup: the human runs `python run.py` (daemon + web GUI) and watches the
trace in a browser. You connect to the **same daemon** and share their view.

**First, check the daemon is up** — nothing works without it:

    python3 -m pyscoppy state      # prints the shared settings (or says it's not running)
=======
The repository is public: it may be
mirrored, and history is forever. No secret, address, MAC, serial number,
domain, user name, person's name or absolute home path goes into a commit,
comment or document; use placeholders (`<your-forge>`, `<lan-subnet>`,
`aa:bb:cc:dd:ee:ff`, `~/…`). The values live in untracked files, which are
never printed, pasted or committed. Passwords and keys live in KeePassXC,
never in the repository or in `work/`. `scripts/check.sh` fails on anything
that looks like one; private patterns go in the untracked
`.secret-patterns.local`.

## Long runs stay visible

Run what takes more than a minute or two as a background task, its output
neither redirected nor filtered, so the user can follow it live and the
session can still answer; read the output when it ends. Run output is not
saved to files. Check that the task really started; a watcher reports
silence and stalls as well as the end.
>>>>>>> after updating

- If it prints state, you're in the live session — go ahead.
- If it's not running, bring up the **whole session yourself** so the human only
  has to click a link. Start the combined daemon + GUI **detached** (it must
  outlive the tool call that launches it — in Claude Code run it as a background
  process; otherwise `nohup … &` / `setsid`):

<<<<<<< before updating
      python3 -m pyscoppy up            # daemon + GUI together (same as run.py)

  Then confirm it came up (`python3 -m pyscoppy state` returns settings) and give
  the human the URL: **http://127.0.0.1:8077**. If they're on another machine,
  start it with `python3 -m pyscoppy up --host 0.0.0.0` and hand them
  `http://<this-host-LAN-IP>:8077`. **Never start a second daemon** — only one host
  can hold `/dev/ttyACM0`; the launcher refuses if one is already up.

**Your eyes** (the same data the human sees in the GUI):

    python3 -m pyscoppy state          # current settings: channels, timebase, trigger, ranges…
    python3 -m pyscoppy stream         # live per-channel voltage stats
    python3 -m pyscoppy grab --plot    # grab a chunk of samples + an ASCII plot

**Your hands** — a setting change is applied to the Pico *and broadcast to the
human's GUI*, tagged as changed by `agent`:

    python3 -m pyscoppy set --run stop
    python3 -m pyscoppy set --channels 0,1 --trigger auto --sample-rate 500000

`python3 -m pyscoppy --help` (and `<cmd> --help`) is the full, self-describing
command reference — you shouldn't need to read the source to operate the scope.

**Etiquette:** every change alters the human's live view, and hardware changes
(input range, signal generator, trigger, sample rate) change what the instrument
is physically doing — so say what you're about to change and why before you do it.
The human's own changes come back to you the same way (tagged `web`), so you can
follow along in `stream`. `info` (device identity) talks to the serial directly,
so it only works while the daemon is **stopped** — don't run it mid-session.

## What you can set — and what only the human can

**Shared settings** live on the device and are broadcast to the human's GUI, so
**you can push them** and the human sees them change. The CLI `set` covers the
common ones:

    python3 -m pyscoppy set --channels 0,1 --trigger auto --sample-rate 500000 --run run

For the knobs the CLI doesn't expose, send any of these keys straight to the
daemon (one call), then read `state` to confirm:

    python3 -c "from pyscoppy.dclient import DaemonClient as D; c=D(role='agent'); \
      c.set(trig_type=1, trig_level=200, pre_trigger=25, vrange={'0':2}); c.close()"

| key | meaning | values |
|-----|---------|--------|
| `channels` | enabled channels | list, e.g. `[0,1]` |
| `timebase_centi_us` | time/div base | int, units of 1/100 µs |
| `sample_rate` | fixed rate (0 = Auto) | Hz; `< 2000` forces continuous mode |
| `max_sr` | device rate ceiling | code 0=500k, 2=1.3M, 4=2M, 5=2.5M |
| `run_mode` | run / stop / single | 0 / 1 / 2 |
| `trig_mode` | none / auto / normal | 0 / 1 / 2 |
| `trig_type` | edge | 0 rising / 1 falling |
| `trig_level` | trigger level | **raw 0–255**, not volts |
| `trig_channel` | trigger source | channel id |
| `pre_trigger` | pre-trigger | percent 0–100 |
| `vrange` | front-end input range per ch | `{"0": id}` — lower id = wider volts |
| `auto_vrange` | auto-pick range per ch | `{"0": true}` |
| `logic_mode` | scope ↔ logic analyzer | bool |

The signal generator is its own command (func: 0 off, 1 square, 2 sine):
`c.send({"cmd":"siggen","func":1,"gpio":22,"freq":1000,"duty":50})` (GP22 on the
FScope; gpio 255 = firmware default).

**GUI-local settings are browser-only — you CANNOT push them** to a running
browser (there's no daemon command for them); you can only ask the human to click,
or change their behaviour by editing `pyscoppy/web/` (that's developing the GUI,
not driving a live one). These are display-side (kept in the browser, not the
daemon): Volts/Div
display zoom, vertical/horizontal **position**, **probe** factor, **cursors**, the
**view** (YT / XY / FFT / combined), **FFT** window/scale/span, the **math** op,
which **measurements** show, trace width, roll mode. So to make the human's screen
match yours: set the shared knobs above, then tell them which display buttons to
press.

## What data you get, and how to read it

`grab` returns raw 8-bit ADC counts for one channel (one device record):

    {"channel": 0, "rate": 500000, "data": [0..255, …]}

`stream` / the live frame carries every enabled channel plus calibration and
measurements:

    {"type":"frame", "rate":<Hz>, "channels":{"0":[0..255,…]},
     "cal":{"0":[min_v,max_v]}, "meas":{"0":{"min":…,"max":…,"freq":…, …}}}

Convert a raw sample to volts with that channel's active range:

    volts = cal_min + sample / 255 * (cal_max - cal_min)

`grab` omits `cal`, so take it from `state["voltage_ranges"]` for the channel's
current `vrange`, or just read one `stream` frame (it already includes `cal`). A
bare Pico has no front-end → range is 0–3.3 V (`cal = [0, 3.3]`).

**Scope vs logic analyzer.** Scope mode (default) gives calibrated analog volts as
above. Switch to the **logic analyzer** with `logic_mode=True`: the frame then
carries `"logic": [byte, …]` instead of `channels`, each byte = 8 digital inputs —
bit *b* is **D*b* = GP(6+*b*)**, so D0–D7 = GP6–GP13. No volts, just highs/lows.
See [HARDWARE.md](HARDWARE.md) for the analog ranges and full pin map.

## What works today (validated on live firmware v18)

- The framing parser/encoder, `SYNC`/`SAMPLES` decoders, and the v18 auth token
  (`compute_auth_token`, `build_sync_response_v18`) in
  [`pyscoppy/protocol.py`](pyscoppy/protocol.py) all match the hardware.
- Calibrated two-channel capture, trigger, timebase/sample-rate/range control,
  signal generator, and a browser scope (YT/XY/FFT, cursors, math, the full
  measurement set, CSV export, logic-analyzer mode). See [README.md](README.md).

## Key facts that took real work to find

- **v18 handshake needs an auth token** (4 bytes) and response version 3 — see
  PROTOCOL.md §6b. Token = `MD5(str(nonce+693)+"Err[45]:9397")[:4]`, nonce from
  SYNC offset 14.
- **SAMPLES channel byte** packs channel in the LOW nibble, range in the HIGH
  nibble (`ch_id | range<<4`) — the OPPOSITE order from the SYNC calibration
  table. Don't unify them (see `decode_samples`).

## Gotchas — operating vs. developing

**While operating the scope (these can bite a normal session):**

- **High sample rates drop samples.** Above ~150 kS/s the RP2040 can occasionally
  drop a sample, so frequency/timing reads may jitter; for rock-steady
  measurements pick a lower fixed `sample_rate`.
- **If the scope goes silent**, the daemon normally auto-reconnects (e.g. after a
  replug, or the device moving to a new node) — usually just wait. To force it:
  `python3 -c "from pyscoppy.dclient import DaemonClient as D; c=D(); c.send({'cmd':'reconnect'}); c.close()"`.
  As a last resort, ask the human to **physically replug** the Pico (this resets
  the per-session nonce, so the daemon re-handshakes cleanly).
- Only **one** USB host can hold `/dev/ttyACM0` (`2e8a:000a`), so don't run `info`
  or a second daemon mid-session.

**Only while developing the protocol/driver (not normal use):**

- **CLOCAL is mandatory** on the tty, or host→device writes are silently dropped
  (0 bytes). See `serial_port.py`.
- **Flooding the firmware with malformed `SYNC_RESPONSE`s wedges it** until a
  physical replug (it goes silent). When hacking the handshake, send *one*
  candidate, watch a couple of seconds for a type-61 frame, and replug between
  rounds rather than flooding. This — not normal operation — is what ever made
  replugs necessary.

## Repo conventions

- **stdlib-only** — no third-party packages at all (the `grab --plot` output is a
  built-in ASCII renderer, not matplotlib). Keep it that way so it runs anywhere.
  (pyright is the one *dev-only* tool, used for type-checking — never imported at
  runtime.)
- Code and docs in English. The whole package type-checks clean under Pyright /
  Pylance **strict** (`pyrightconfig.json` covers `pyscoppy`, `run.py` and
  `tests`) — keep it green.
- **Before pushing, run `./scripts/check.sh`** — it byte-compiles, runs the
  unit tests (`tests/`, hardware-free, stdlib `unittest`), pyright, shellcheck
  and a secret scan, exactly the gate CI enforces (`.github/workflows/ci.yml`,
  which calls the same script). Its shared steps come from repo-template
  (`scripts/lib/gate.sh`); change those there, not here.
  Add a regression test when you nail down a new protocol fact.
- Update PROTOCOL.md's validation status when you confirm or refute something on
  real hardware.
=======
A change passes on the outcome it is for, compared with a known-good
reference: a file against its expected contents, a service against an
answer it gives. That a command exited 0 does not show it worked; what the
user reports from a screen is a result too. Write "works" or "done" into the
repository only from such a check.

## Working files go in work/

An agent's own temp directory may not be on the host's filesystem, so a path
reported from there is one the user cannot open. Downloads, images and test
harnesses go in `work/`: the directory is committed, its contents are
gitignored, and anything in it can be deleted at any time. Secrets stay out
of it. Nothing that must last (a key, state) goes in `/tmp`; say where such a
file is. Open items, plans and dated checks go in `work/later.md`, in the
language of the conversation; never a TODO file or a plans section in the
repository. Files the work keeps needing go into the repository.

## Commits

Subject `<area>: <summary>` in lower case, body saying why. Commit as the work
goes, straight to main unless several commits belong together; push only after
the user has looked at it, unless they say otherwise. Add files by name and
read `git diff --cached --stat` before committing, so no generated file goes
in. No upstream issue or PR reference in a commit: a mirror would leave a
trace in that project. Run `scripts/check.sh` before pushing: it is exactly
what CI runs.

## Comments and documents

A comment says what the code does and why the tricky part is so, in a line or
two. A fact has one home and the others link to it: a script's header
describes the script, a document links to it rather than repeating it, and
the README stays a map.

## Scripts carry their extension

A script is `NAME.sh` or `NAME.py`, a template of one `NAME.sh.j2`, so that
the checks find it by its name; the command it is installed as may drop the
extension. A file goes without one only where something requires the bare
name: an initramfs hook, a `run-parts` directory, a file in an image's
overlay tree.

## Files the template manages

Files that say "Managed by repo-template", and this file above the line that
closes the shared rules, are overwritten by the template's next update:
change them in repo-template. This repository's own checks go in `scripts/check.sh`,
its secret-scan exceptions in `.secret-allow`.

<!-- Managed by repo-template above this line; this repository's own rules follow. -->

## This repository

Read only what the task needs:

| For | Read |
|---|---|
| What the repository is, its layout, the commands | [README.md](README.md) |
>>>>>>> after updating
