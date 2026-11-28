<p align="center">
  <img src="docs/images/icon.png" width="120" alt="Guardian icon"/>
</p>

<h1 align="center">guardian-macos</h1>

<p align="center">macOS agent of <strong>Guardian</strong> — a lightweight Endpoint DLP</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-macOS-black?logo=apple&logoColor=white" alt="macOS"/>
  <img src="https://img.shields.io/badge/rule%20engine-C%2B%2B%2017-00599C?logo=cplusplus&logoColor=white" alt="C++17 rule engine"/>
  <img src="https://img.shields.io/badge/coverage-%E2%89%A580%25-brightgreen" alt="coverage gate"/>
</p>

---

macOS agent of **Guardian**. It denies opening protected files (secrets such as `.env` and `~/.ssh`) to processes on an admin-managed blocklist (browsers, AI apps, anything the admin adds). Decisions use metadata only; file contents are never inspected. The agent consists of a menu bar app (GuardianApp), an Endpoint Security system extension (DlpExtension) and an Objective‑C++ bridge (CoreBridge) to the shared C++17 rule engine from [guardian-core](https://github.com/EugeneHil/guardian-core). Policies live on a server and are pulled over pinned HTTPS. Failures fail open: the agent must never block the user's work.

## Demo

The menu bar app shows protection status and policy sync; every denied open shows up as an event in the server's web panel:

<p align="center">
  <img src="docs/images/popover.png" width="300" alt="Menu bar popover: protection active, policy synced"/>
  &nbsp;&nbsp;&nbsp;
  <img src="docs/images/events-panel.png" width="520" alt="Web panel: Safari blocked from opening an .env file"/>
</p>

**Walkthrough** — 10 minutes, RU voiceover, EN subtitles:

<p align="center">
  <a href="https://www.youtube.com/watch?v=7OBHxwS6VsM">
    <img src="https://img.youtube.com/vi/7OBHxwS6VsM/maxresdefault.jpg" width="560" alt="Guardian walkthrough video"/>
  </a>
</p>

- Design: [docs/superpowers/specs/2026-10-20-guardian-design.md](docs/superpowers/specs/2026-10-20-guardian-design.md)
- Plans: [docs/superpowers/plans/](docs/superpowers/plans/)
- Decisions: [docs/adr/](docs/adr/)
- End-to-end checklist: [docs/e2e-checklist.md](docs/e2e-checklist.md)

## Architecture

```mermaid
flowchart LR
  subgraph Mac["Mac (VM for ES debugging)"]
    subgraph App["GuardianApp (SwiftUI, menu bar)"]
      Sync["PolicySync (HTTPS + SPKI pin)"]
      Up["EventUploader"]
      Link["XPC client"]
    end
    subgraph Ext["DlpExtension (system extension, root)"]
      ES["ES client: AUTH_OPEN, fast path"]
      Store["PolicyStore (on-disk cache)"]
      Queue["EventQueue (bounded)"]
      Bridge["CoreBridge (Obj-C++)"]
    end
    Kernel["Endpoint Security"]
    Core["guardian-core (C++17 rule engine)"]
  end
  Server["GuardianServer (Windows VPS, HTTPS :8443)"]
  Kernel <--> ES
  ES --> Bridge --> Core
  ES --> Queue
  Store --> Bridge
  Link <-->|"NSXPC"| Ext
  Sync -->|"GET policy, ETag"| Server
  Up -->|"POST events"| Server
  Server -.->|"same engine"| Core
```

The app, not the extension, fetches the policy every 10 s and pushes it to the extension over XPC; the extension keeps an on-disk cache, so enforcement does not depend on the app. The app drains events from the extension and uploads them.

## Quick start in the VM

Endpoint Security needs a restricted entitlement that only a paid Apple account can get, so v0.1 runs ad-hoc signed in a macOS VM with SIP disabled (see [ADR-0001](docs/adr/0001-adhoc-signed-es-extension.md)). Never do this on the host.

1. Prepare the guest as in [docs/vm-setup.md](docs/vm-setup.md) (snapshot `es-ready`, at least 2 vCPU).
2. On the host, build and ad-hoc sign: `scripts/build.sh`.
3. Copy `build/Build/Products/Debug/Guardian.app` into the guest's `/Applications`.
4. Launch it, install the extension, approve it in System Settings (Login Items & Extensions) and grant Full Disk Access as described in [docs/vm-setup.md](docs/vm-setup.md). Whether the app (as opposed to the extension) strictly needs it is confirmed in ADR-0001 after the VM run.
5. In Settings enter the server URL, the SPKI pin and the agent token (from the password manager; never commit them).

The full verification procedure is in [docs/e2e-checklist.md](docs/e2e-checklist.md).

## Build, test, lint

Requires Xcode 27 and [mise](https://mise.jdx.dev) (pins Tuist), plus `swiftlint` and `swiftformat` (Homebrew).

```sh
mise install            # Tuist 4.212.0
scripts/build.sh        # tuist generate, unsigned xcodebuild into build/, then ad-hoc sign (ADR-0001)
scripts/test.sh         # unit tests for DlpExtensionTests and GuardianAppTests (--coverage adds coverage)
scripts/coverage.sh     # tests with coverage, then the >= 80 % line gate (scripts/coverage_gate.py)
scripts/lint.sh         # swiftlint --strict and swiftformat --lint
```

## Diagnostics

The extension writes timing and counter summaries to the unified log once a minute (only when something changed): subsystem `io.github.eugenehil.guardian`, category `diag`. Only numbers and fixed words are logged, never paths or identities.

```sh
log show --last 10m --info --debug --predicate 'subsystem == "io.github.eugenehil.guardian" && category == "diag"'
```

`.debug` lines add per-candidate detail (opener and responsible pid and pid version); see `docs/e2e-checklist.md`.

Debug lines are not persisted by default. To see them afterwards, run `sudo log config --subsystem io.github.eugenehil.guardian --mode "level:debug,persist:debug"` before the run (undo with `sudo log config --subsystem io.github.eugenehil.guardian --reset`) and add `--debug` to `log show`. To watch them live:

```sh
log stream --level debug --predicate 'subsystem == "io.github.eugenehil.guardian" && category == "diag"'
```

## Limitations

From [ADR-0001](docs/adr/0001-adhoc-signed-es-extension.md) and the v0.1 design:

- No paid certificate: the extension is ad-hoc signed and runs only in a VM with SIP disabled and AMFI relaxed. It cannot run on an ordinary Mac.
- Ad-hoc signing and the Full Disk Access grant are done by hand; every rebuild replaces the extension and needs the approval cycle again.
- Deny covers writes as well as reads: policy evaluation sees every open regardless of access mode.
- After `kill -9` the extension is restarted by sysextd; a fail-open window of 15 s was measured on one run (see ADR-0001, "Verified in Plan 4").
- The NSXPC peer requirement can only check the bundle identifier (no Team ID), so a local process that ad-hoc signs itself with that identifier can reach the extension's Mach service.
- Path matching is lexical and case-sensitive: the same file escapes a deny rule under a different spelling of its path (letter case, Unicode normalization, or the `/System/Volumes/Data` firmlink).
- The pinned server certificate has no expiry or hostname check (parity with `curl --pinnedpubkey`); revocation means changing the pin.
- The agent token is stored in the legacy file keychain, and the ad-hoc signature changes with each build, so the token may need to be re-entered after a rebuild.
- Pending events (up to 5000) are kept in a private file in Application Support and sent after a restart; on quit the app makes one upload attempt of at most 3 s. A crash between the extension handing events over and the first save can still lose them. Live block notifications are best effort.
- Drained events can be lost if the XPC reply arrives after the timeout or the app is cancelled (a peek/ack drain is future work).
- One hung process lookup can fill the extension's in-flight cap and temporarily disable evaluation (fail-open by design, logged).
- Threat model is accidental leakage by a non-malicious user. Not defended: renaming, copying or hard-linking a protected file, stopping or uninstalling the agent, tampering with the policy on the device.

## Writing policies

- Process matchers use `teamId`, `signingId`, `signingIdPrefix` or `path` only; `name` is rejected.
- Prefer `signingIdPrefix` or `teamId`. A `path` matcher must be the real executable at open time, not a shim such as `/usr/bin/python3`.

## Roadmap

1. Paid Apple Developer certificate and the real ES entitlement.
2. Notarization.
3. Installer (pkg) and self-update.
4. Tamper protection (stop/uninstall resistance, server-signed policies).
5. NetworkExtension and network filtering.
6. Content inspection (secret patterns).
7. Windows agent.
8. MDM deployment.
