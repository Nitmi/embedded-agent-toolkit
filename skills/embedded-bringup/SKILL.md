---
name: embedded-bringup
description: Coordinate first boot and board bring-up across an exact debug probe, serial console, and optional BLE interface. Trigger when an Agent must identify a connected board, validate firmware and target identity, plan or perform a guarded flash, observe startup, or preserve cross-tool failure evidence.
---

# Embedded Bring-up

Prefer the installed `$embedded-debugger`, `$baud`, and, when relevant, `$ble`
Skills or MCP tools. If a component Skill is unavailable, use that component's
own CLI with structured output after checking its help. The component contracts
still own hardware access and safety gates; do not replace a missing integration
with ad hoc probe, serial, or Bluetooth scripts.

If the project supplies `.embedded/toolchain-lock.json`, validate it with the
installed toolkit's `component_lock.py inspect`, pass it to doctor, and use only
its hash-bound component paths. Do not let environment overrides mask that lock.
Otherwise use a selected workstation lock when available and verify the doctor
reports its lock source. Do not treat ambient PATH readiness as a stable board
station identity.
When a different lock is proposed, run `component_lock.py compare` first and
surface every changed path, version, and hash before selecting it.
If components are missing, keep acquisition separate from board interaction:
run `component_install.py plan` first and install only when the user explicitly
asked for host setup and the bundled catalog reports `complete=true`. Never
substitute guessed URLs or an unpinned package-manager result for an unavailable
catalog artifact. An authenticated Toolkit bootstrap may combine plugin and
catalog component installation only when the user explicitly requested host
setup and supplied separate component and new-lock destinations; this is still
host setup, not authorization to discover or operate hardware.

For a model-only SPI bring-up, use [SPI simulation](../../docs/simulation-spi.md)
and skip board discovery, attach and hardware doctor. Inspect the published
simulation environment, then use native sim/HIL execution and Trace evidence;
model success does not establish physical wiring or driver correctness.
For a model-only watchdog startup or reboot, read
[watchdog simulation](../../docs/simulation-watchdog.md). Use its published
selection and native schemas without hardware discovery; modeled reset and
READY markers do not qualify physical reset or protection.
For model-only RTC0 startup and compare interrupts, read
[RTC simulation](../../docs/simulation-rtc.md). Use its published selection and
native RTC schemas; IRQ samples do not qualify LFCLK, wakeup or physical timing.
For model-only EGU task/event/interrupt startup, read
[EGU simulation](../../docs/simulation-egu.md). Use native EGU schemas and keep
monitor task generation distinct from guest ISR service and physical routing.
For model-only GPIO edge and GPIOTE interrupt startup, read
[GPIOTE simulation](../../docs/simulation-gpiote.md). Preserve CONFIG, input,
event and ISR evidence; input-model success does not qualify physical wiring.
For model-only TIMER0-to-PPI-to-GPIOTE startup, read
[PPI simulation](../../docs/simulation-ppi.md). Use its functional routing profile;
preserve output/model evidence without inferring event alignment or physical timing.
For model-only UARTE1 EasyDMA RX startup, read
[UARTE DMA simulation](../../docs/simulation-uarte-dma.md). Preserve descriptor,
event and guarded-SRAM evidence; model input does not qualify physical DMA.

For the nRF52840 ECB known-answer simulation, use the pinned Renode profile
and public test vectors. See [ECB simulation](../../docs/simulation-ecb.md).

For nRF52840 HFCLK/LFCLK startup and IRQ0 in Renode, use the
[CLOCK simulation guide](../../docs/simulation-clock.md).

For modeled nRF52840 PDM DMA buffer and END IRQ checks, use the
[PDM simulation guide](../../docs/simulation-pdm.md).

## Establish identities

1. Run `python scripts/toolkit_doctor.py --json`. This is host-only and does not
   prove that any adapter or device is available. Treat `ok: true` with
   `complete: false` as a default-CLI environment warning: record it, then use
   only an already installed component integration or a version-checked exact
   executable path. Treat `ok: false` as a real layout, launch, override, or
   version error for the affected component.
2. Read the project, board, firmware, and wiring documentation. Record expected
   target family, supply voltage, boot mode, serial settings, and BLE identity
   claims separately.
3. Use the component Skills' read-only discovery flows. Record the exact probe
   selector and target, serial port USB identity, and observed BLE identifier.
   Never merge devices solely because friendly names or USB product strings
   resemble one another.
4. When multiple interfaces or candidate boards must be correlated, use the
   optional host-only `board-registry` on saved component JSON as described in
   [offline board identity resolution](../../docs/board-registry.md). A resolved
   board ID constrains later selections but does not prove target or firmware
   identity and grants no hardware operation.
5. Create an identity ledger that labels each relationship as observed,
   documented, or inferred. An inference cannot satisfy a write confirmation.

## Bring up in stages

1. Observe the serial console without transmitting and with DTR/RTS false.
2. Inspect the firmware artifact offline and compare its architecture, target,
   layout, and hash with project evidence.
3. Ask `$embedded-debugger` to produce the exact flash plan. Surface its ranges,
   erases, resets, effects, exclusions, tool identity, and confirmation digest.
4. For a one-shot flash, execute only after the user provides the current exact
   confirmation required by the component. For iterative development, use
   [bounded flash sessions](../../docs/bounded-flash-sessions.md) only when the
   exact installed debugger exposes `flash session` and the user approves its
   scope digest once. Keep that executor alive; it checks each fresh plan and
   expires after its count, deadline, failure, or process exit. Without that
   native interface, never auto-forward a plan digest or treat prior approval
   as standing authorization. Never retry a failed flash automatically.
5. After cleanup, observe bounded startup logs. Use BLE discovery only after the
   firmware is expected to advertise, and keep it read-only until identity is
   resolved.
   If startup is exposed through RTT, read
   [bounded RTT workflows](../../docs/rtt.md). Bind the initialized control-block
   address to the exact ELF, preserve native summary/JSONL, and account for RAM
   read-cursor consumption. Do not infer firmware readiness from capture success.

## Decide from evidence

Success needs a device-level assertion, such as the expected build identity and
a bounded ready event. Process exit alone is insufficient. On failure, preserve
the flash result, cleanup evidence, serial raw bytes and timestamps, firmware
hash, exact identities, and tool versions. Invoke `$incident-capture` when a
target snapshot is needed; do not silently halt, reset, resume, or reflash while
collecting failure evidence.
