# Versioned releases

Local 0.46.0 adds [nRF52840 PDM buffer and END IRQ tests](simulation-pdm.md)
through published Sim Runner 0.18.0, HIL Runner 0.23.0 and Trace 0.23.0.
The simulation, instrument and standalone Trace pins bind 123, 104 and 36 files.
Saved views preserve PCM identities, raw monitor and guest spans, failure,
and unknown fault effects.

Local 0.45.0 adds [nRF52840 CLOCK startup and IRQ tests](simulation-clock.md)
with published Sim 0.17 / HIL 0.22 / Trace 0.22. The simulation, instrument
and standalone Trace routes bind 120, 103 and 35 installed files respectively.

Version 0.44.0 adds [ECB known-answer and buffer-fault tests](simulation-ecb.md)
with published Sim 0.16 / HIL 0.21 / Trace 0.21 and 117 simulation payload files.
Instruments use lab 0.11 / HIL 0.12 / Trace 0.21 (102 files), and standalone Trace
selects the same 34-file payload.

Published [0.43.0](https://github.com/Nitmi/embedded-agent-toolkit/releases/tag/v0.43.0)
introduces [UARTE1 EasyDMA RX and descriptor faults](simulation-uarte-dma.md)
with Sim 0.15 / HIL 0.20 / Trace 0.20 (114 simulation files) and 101 instrument files.

Published [0.42.0](https://github.com/Nitmi/embedded-agent-toolkit/releases/tag/v0.42.0)
routes [PPI](simulation-ppi.md) through sim0.14/HIL0.19/Trace0.19 (111 simulation
files), with 100 instrument and 32 standalone Trace files. UARTE defaults reject
this older environment without fallback; its original pins/installations remain.

Published [0.41.0](https://github.com/Nitmi/embedded-agent-toolkit/releases/tag/v0.41.0)
routes GPIOTE inputs through sim0.13/HIL0.18/Trace0.18 (108 simulation files),
with 99 instrument and 31 standalone Trace files. PPI defaults reject this older
environment without fallback; its original pins and installed environments remain.

Published [0.40.0](https://github.com/Nitmi/embedded-agent-toolkit/releases/tag/v0.40.0)
routes EGU through sim0.12/HIL0.17/Trace0.17 (105 simulation files), with 98
instrument and 30 standalone Trace files. GPIOTE defaults reject this older
environment without fallback; its original pins and installed environments remain.

Published [0.39.0](https://github.com/Nitmi/embedded-agent-toolkit/releases/tag/v0.39.0)
routes RTC through sim0.11/HIL0.16/Trace0.16 (102 simulation files), with 97
instrument and 29 standalone Trace files. EGU defaults reject this older
environment without fallback; its original pins and installed environments remain.

Published [0.38.0](https://github.com/Nitmi/embedded-agent-toolkit/releases/tag/v0.38.0)
routes watchdog evidence through sim0.10/HIL0.15/Trace0.15 (99 simulation files),
with 96 instrument and 28 standalone Trace files. RTC defaults reject this older
environment without fallback; the older pin and installed environment stay intact.

Published [0.37.0](https://github.com/Nitmi/embedded-agent-toolkit/releases/tag/v0.37.0)
routes SPI/LM74 through sim0.9/HIL0.14/Trace0.14 (97 simulation files), with
96 instrument and 28 standalone Trace files. RTC selection is local above;
its new defaults reject older/mixed environments rather than falling back.

Published [0.36.1](https://github.com/Nitmi/embedded-agent-toolkit/releases/tag/v0.36.1)
selects the Trace0.13.1 performance patch for standalone, simulation and
instrument evidence, with 28/95/96 files. New defaults reject those older
environments rather than silently falling back. Static readiness does not
authenticate an interpreter, release signature, backend runtime or physical device.

Local 0.35.0 adds [saved thermal ROI routing](instrument-thermal.md), using
published lab0.11/HIL0.12/Trace0.12 and 96 installed payloads. It retains digital,
waveform and load evidence compatibility, historical candidate mode and independent
simulation/native station selections. This source version is not a published
Toolkit release until its own CI/provenance and Release workflow complete.

Toolkit 0.31.0 adds [WASM simulation routing](simulation-wasm.md) with published
sim 0.7.0 / HIL 0.8.0 / Trace 0.8.0 as its default optional simulation pin
(69 installed files). Native station selection remains independent.

## Contents and scope

Toolkit [0.31.0](https://github.com/Nitmi/embedded-agent-toolkit/releases/tag/v0.31.0) retains the [fault workflow](simulation-faults.md), with
published sim 0.7.0 / HIL 0.8.0 / Trace 0.8.0 as the default simulation pin (69 files).
The separate `simulation-candidates.json` records exact selected local identities
with no claimed tag or release URL and is selected only by explicit candidate flags.
Both pins are checked during archive build/verify/install. Use each release's
matching bundled `release.py`; its required layout is versioned.

It retains optional S3/C3/nRF52840 simulation routing.
Its `simulation-runtime.json` v2 pins published sim-runner 0.7.0, HIL Runner 0.8.0
and Embedded Trace 0.8.0 by release tag, source commit, exact wheel URL/hash and
69 installed payload files. The earlier local candidate record preserves its
declarations even when its wheel bytes match these releases; normal WASM use
does not require candidate flags. See [simulation setup](simulation.md) for independent
attestation verification. The inspector remains file-only and does not download,
install or authenticate a remote release. The existing hardware/offline pins,
native component catalog and default workstation selection remain unchanged.

It retains optional [Embedded Trace timelines](embedded-trace.md) for saved serial/RTT
evidence and explicit static Python environment checks. It retains the optional
[HIL Runner workflow](hil-runner.md), installed payload inspection, offline
test-contract JUnit export and firmware-inspect 0.3.0
code-address and DWARF source-line lookup with offline PC/LR guidance alongside
exact ELF symbol and RTT address workflows. Upgrading the plugin preserves
existing workstation locks and does not require reinstalling components.
It also includes file-only RTT inspect/preview/extract commands;
see [RTT saved-log inspection](rtt.md#inspect-saved-logs-without-a-device).
It also includes bounded RTT contract stages and offline summary/JSONL
verification. The portable **plugin-only** release contains the four
orchestration Skills, their references, host-only scripts, user documentation,
license, the strict component catalog, and both plugin manifests. Component executables, component MCP servers,
Git internals, tests, local hardware evidence, and build outputs are not bundled.
Use Python 3.11 or newer for the release commands; only the standard library is
required. The bundled v2 catalog pins attested standalone Windows x86_64 releases
of all three core component CLIs, including `embedded-debugger 0.2.5`, and the
optional offline `board-registry 0.2.3` resolver and selection-contract generator,
plus `firmware-inspect 0.3.0` for local ELF/HEX/BIN analysis, exact ELF symbols
and code-address/DWARF line queries. Optional tools require
explicit `--include-optional` selections; defaults remain unchanged.

The archive has a single `embedded-agent-toolkit` root. Its
`release-manifest.json` binds the source commit and every payload file's SHA-256
and byte count. ZIP member order, permissions, and timestamps are fixed. Entries
are stored without compression, making identical commit inputs byte-for-byte
reproducible without depending on a compression-library version. Development
cachebuster suffixes are removed from the packaged manifests, not from installed
Codex settings.

## Build locally

After tests and a cohesive commit, from this repository:

```powershell
python scripts/release.py build --output-dir dist --json
python scripts/release.py verify dist/embedded-agent-toolkit-0.31.0.zip --checksum dist/embedded-agent-toolkit-0.31.0.zip.sha256 --json
```

The builder requires a clean worktree and reads pinned Git blobs rather than
checkout files, so Windows line-ending conversion cannot change the package.
It refuses existing release outputs; use another output directory to reproduce
a build. Neither command accesses hardware. Building does not create a Git tag,
push commits, or publish a remote release.

## Bootstrap without cloning

The Toolkit release is `0.31.0`; its tagged release
publishes `bootstrap.py` as a separately attested asset.
Download and authenticate the script before executing it:

```powershell
gh release download v0.31.0 --repo Nitmi/embedded-agent-toolkit `
  --pattern bootstrap.py
gh attestation verify bootstrap.py `
  --repo Nitmi/embedded-agent-toolkit `
  --source-ref refs/tags/v0.31.0 `
  --signer-workflow Nitmi/embedded-agent-toolkit/.github/workflows/release-attestation.yml `
  --deny-self-hosted-runners
python bootstrap.py --install-root C:\Tools\embedded-agent-toolkit --json
```

Keep the exact `bootstrap.py` filename because it is part of the attestation
subject. The bootstrap requires Python 3.11+, an authenticated GitHub CLI, and
network access to GitHub. It verifies its own bytes again, downloads the exact
release ZIP and checksum into a temporary directory with strict size and redirect
limits, verifies the archive's attestation, requires both attestations to name
the same tag commit, and extracts only the fixed installer scripts before running
the existing package installer. Downloads and extracted scripts are deleted when
the command exits.

The optional `--lock-output`, `--baud`, `--blea`, and `--debugger` arguments must
be supplied together. When supplied, the final installer invokes those three
executables only with `--version`, creates the component lock, and runs strict
doctor. Alternatively, pass one existing `--component-lock`; it is validated,
left byte-for-byte unchanged, and used for strict doctor. The existing-lock and
new-lock modes are mutually exclusive. No device discovery or hardware access
occurs.

For a new workstation, use the catalog-backed mode instead of supplying three
paths manually:

```powershell
python bootstrap.py `
  --install-root C:\Tools\embedded-agent-toolkit `
  --component-install-root C:\Tools\embedded-agent-components `
  --lock-output C:\Tools\embedded-agent-toolkit\component-locks\workstation.json `
  --include-optional board-registry `
  --json
```

This explicit mode downloads the three core assets plus only optional assets
named by `--include-optional`. Every asset is pinned by the catalog in
the authenticated Toolkit release, installs them into versioned directories,
creates the new lock, and runs strict doctor. It cannot be combined with an
existing lock or explicit component paths. The default remains plugin-only.
In Toolkit `0.18.0` or newer, add `--include-optional firmware-inspect` for the
inspector, either alone or alongside `--include-optional board-registry`. This is
not available from the earlier published `0.17.0` bootstrap.
The component root and generated lock must remain outside the immutable plugin
directory.

`--timeout` is the bound for each download or component process, not for the
whole multi-component transaction. Bootstrap derives a finite outer deadline
from the selected mode so all selected downloads and required version checks can
each consume their declared bound without an early parent timeout. Catalog-backed
installation accepts up to 600 seconds per operation; existing-lock and explicit
local-executable modes retain their 30-second maximum. Bootstrap accepts a minimum
of 1 second and defaults to 30 seconds. Plugin-only mode permits 1–600 seconds for
network operations and keeps a separate 30-second installer deadline.

Starting with Toolkit 0.24.1, bootstrap validates the mode, mutually exclusive
arguments, required companion options, and timeout before resolving GitHub CLI,
authenticating or downloading anything. For example, `--component-lock lock.json
--timeout 90` returns an error identifying the 30-second limit without starting
an installer or component. Use the default timeout with an existing local lock;
use longer timeouts only in plugin-only or catalog-download mode. This does not
change version checks, trust verification, or hardware permissions.

## Install a downloaded version manually

Use the release script from a trusted source checkout. Obtain the ZIP and its
checksum from a trusted channel, then install into a directory you own:

```powershell
python scripts/release.py install dist/embedded-agent-toolkit-0.31.0.zip `
  --checksum dist/embedded-agent-toolkit-0.31.0.zip.sha256 `
  --install-root C:\Tools\embedded-agent-toolkit `
  --lock-output C:\Tools\embedded-agent-toolkit\component-locks\workstation.json `
  --baud C:\Users\you\.local\bin\baud.exe `
  --blea C:\Users\you\.local\bin\ble.exe `
  --debugger C:\Tools\embedded-debugger\embedded-debugger.exe `
  --json
```

This creates `C:\Tools\embedded-agent-toolkit\0.31.0\embedded-agent-toolkit`,
then creates the requested component lock and runs strict doctor against the
installed plugin. The three component executables are invoked only with
`--version`; no hardware command is run. All four setup options (`--lock-output`,
`--baud`, `--blea`, and `--debugger`) are optional as a group: omit all four to
perform plugin-only installation with the earlier behavior.

An existing lock is rejected before installation and is never overwritten. If
strict doctor fails after a new lock is created, that lock is removed; the
verified, inactive version directory is retained for diagnosis. The combined
command does not activate Codex, install component CLIs, edit PATH or persistent
environment variables, modify marketplaces, or launch MCP servers.

To install a new Toolkit release while retaining an already reviewed component
selection, use the same command with only:

```powershell
  --component-lock C:\Tools\embedded-agent-toolkit\component-locks\workstation.json
```

The installer validates all locked hashes before creating the plugin version
directory, then runs strict doctor from the installed plugin. It never rewrites
the supplied lock. Use `component_lock.py compare <current> <candidate> --json`
before deliberately selecting a different lock.

On another OS, choose an appropriate explicit install root. Archive validation
completes before installation begins: the checksum, manifest inventory, member hashes,
sizes, versions, paths, regular-file types, and plugin service boundaries must
all pass. Traversal, absolute paths, Windows alternate streams/reserved names,
case collisions, links, and extra archive members are rejected.

An identical existing version returns `already_installed`. A modified or
incomplete directory is never merged or overwritten. An I/O failure can leave
a partial new directory; it remains inactive and is retained for inspection.
No cleanup of old versions or user files happens automatically.
The installed Python entry points disable bytecode cache writes before importing
their sibling modules. Running release, component-install, and doctor commands
therefore preserves the manifest-verified directory exactly.

Installation here means verified local files, **not activation in Codex**. The
installer does not execute anything from the ZIP, install CLIs, edit PATH,
modify marketplaces, or launch MCP servers. Add the returned `plugin_path` as
a local plugin through your Agent host's supported installation flow. Do not
select its parent version directory. Keep BLEA's component MCP registration in
the BLEA plugin, and debug-target configuration in the project.

## Upgrade and roll back

Install a later release under the same install root. Each version occupies a
separate directory; the prior version is retained. Activate the new plugin path
in the host and use a new task to load its Skills. To roll back, select the old
path again. These commands deliberately do not switch the active plugin.

For an existing source-backed personal marketplace, updating that source and
reinstalling its existing entry is a separate development workflow; extracting
a release elsewhere does not redirect the marketplace or refresh its cache.
Do not edit marketplace files to pretend the new package is already active.

Run the installed `scripts/toolkit_doctor.py --strict --json` after configuring
component executables. Doctor is host-only; it reports actual CLI versions and
layout readiness, not firmware readiness or hardware compatibility.

SHA-256 detects changed content relative to the supplied checksum. A checksum
delivered with a maliciously replaced archive is not publisher authentication.
For tagged GitHub builds, verify the repository-bound artifact attestation as
described in [release provenance](provenance.md). Until that remote workflow has
successfully run, a local candidate has integrity evidence but no GitHub
attestation. Artifact provenance is not Windows code signing.
