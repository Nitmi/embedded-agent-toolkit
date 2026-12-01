# nRF52840 CLOCK simulation

Toolkit 0.45.0 selects released Sim Runner 0.17.0, HIL Runner 0.22.0 and
Embedded Trace 0.22.0. Use an isolated environment with the authenticated
wheels and inspect it as described in the [simulation guide](simulation.md).
The simulation pin covers 120 installed files.

Use Sim Runner's `nrf52840-clock-v1` profile with its repository's
Rust fixture, its complete BUILD and READY markers, and a hash-bound Renode
1.17.0 runtime. The native plan fixes the virtual budget at 40 ms. In the
nominal scenario the guest services both HFCLK and LFCLK through IRQ0.
The runner records five paused snapshots around startup, IRQ service and stop.
See the [native profile](https://github.com/Nitmi/sim-runner/blob/v0.17.0/docs/nrf52840-clock.md)
for the build and commands.

| Native fault option | LFCLK observation after IRQ service | Native verdict |
| --- | --- | --- |
| `none` | The guest cleared the event | Passed |
| `clock-lf-event-missing` | The host model control removed the pending event before service | Failed |
| `clock-lf-irq-mask` | The event is still pending and its interrupt is masked | Failed |

Use one HIL suite per fault when collecting both negative examples. HIL stops
after the first failed or indeterminate case and retains `not_run` for later
cases. Use its `trace-input.json` for completed cases or select a saved native
report and its adjacent artifacts. Compare the guest ISR lines with the
model spans and keep the native verdict and unknown effects in filtered and
empty views.

The Renode model applies CLOCK task changes synchronously. Acceptance covers
the fixed modeled register and IRQ behavior. The physical clock and timing
qualification fields remain false.
