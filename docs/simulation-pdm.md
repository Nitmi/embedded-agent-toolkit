# nRF52840 PDM simulation

Follow the [simulation setup](simulation.md) to authenticate and inspect the
published Sim Runner 0.18.0, HIL Runner 0.23.0 and Trace 0.23.0 wheels.
The default pin covers 123 installed files.

Use the fixed `nrf52840-pdm-v1` profile, its [native fixture and commands](https://github.com/Nitmi/sim-runner/blob/v0.18.0/docs/nrf52840-pdm.md)
and the bound Renode 1.17.0 runtime. Sim Runner generates two 128-byte
synthetic PCM channels and checks four DMA words between two guard words.
The guest supplies its BUILD identity and one END IRQ29 sample. The report
also binds three paused model snapshots.

| Fault option | Evidence to expect | Native verdict |
| --- | --- | --- |
| `none` | Four expected stereo words and intact guards | `passed` |
| `pdm-short-maxcnt` | Two words written and two sentinel words retained | `failed` |
| `pdm-channel-swap` | The two channel halfwords are swapped | `failed` |

Use a separate HIL suite for each negative control. The first failed or
indeterminate case stops the suite and leaves later cases `not_run`. If the
guest IRQ evidence is missing, its BUILD mismatches or the recorded
observations are incomplete, preserve an unknown fault effect.

Native `inspect-report` recomputes assertions from the saved inputs and
captures. Import the completed HIL suite's `trace-input.json` or the native
report with its adjacent artifacts. Trace checks PCM and raw byte bindings
on import. Filtered and empty saved views retain `pdm_pcm`,
`pdm_observation_spans`, `pdm_sample_spans`, any recorded fault span, and the
native verdict.

The fixed run requests 2 ms of virtual time. The modeled peripheral can
continue writing after raising STOPPED, so the runner sets MAXCNT to zero
during teardown. Coverage is limited to the modeled buffer and IRQ behavior.
Physical audio, timing and board qualification remain unverified.
