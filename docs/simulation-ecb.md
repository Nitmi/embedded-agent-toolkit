# nRF52840 ECB known-answer and buffer-fault simulation

Toolkit 0.44.0 selects published Sim Runner 0.16.0, HIL Runner 0.21.0 and
Embedded Trace 0.21.0. Follow [simulation setup](simulation.md) to authenticate
the wheels and inspect the 117 pinned files in the isolated environment.

## Plan a simulation

Build the public-vector fixture from Sim Runner 0.16.0's
`examples/nrf52840-ecb/build.py` in a fresh directory. The fixture exercises
the fixed Renode 1.17.0 model with four NIST AES-128 known-answer vectors,
each used twice. Use only public test vectors and bind the firmware hash,
BUILD marker and Renode runtime lock explicitly.

```powershell
$python = '<simulation-venv>\Scripts\python.exe'
& $python -I -B -m sim_runner plan --backend renode `
  --profile nrf52840-ecb-v1 --fault none `
  --runtime-lock '<renode-lock.json>' --runtime-sha256 '<lock-sha256>' `
  --firmware '<firmware.bin>' --firmware-sha256 '<firmware-sha256>' `
  --ready-line 'SIM_NRF_ECB_READY v1' `
  --build-line 'SIM_NRF_ECB_BUILD <build-id>' `
  --heartbeat-prefix SIM_NRF_ECB_SAMPLE --output '<new-plan.json>'
```

Always select a fault explicitly, including `none`. Use the native
`embedded-sim-runner.ecb-plan.v1` and `embedded-sim-runner.ecb-report.v1` schemas
and pass the plan/report SHA-256 to the native commands. For suites, bind
the exact Sim Runner 0.16.0 wheel in HIL's `simulation-spec.v1`. HIL preflights
the entire suite, attempts each case once and stops on failure. Put separate
negative paths in separate suites so each can produce evidence.

## Read the evidence

- The 40 virtual ms schedule produces sixteen paused PRE/POST snapshots with
  32 fields each, including ECB registers and both guarded SRAM contexts.
- `plaintext-stuck` freezes the main input at the fourth vector. The
  `context-redirect` case selects the alternate valid context and leaves the
  intended output poisoned. Both start before the fifth operation.
- An observed effect retains the failed nominal verdict. Wrong BUILD leaves
  guest identity and fault effects unknown. Unsupported MMIO records
  `MODEL_COVERAGE_FAILED` with unevaluated assertions.
- Trace preserves the ciphertext, raw snapshot spans, fault marker, and native
  result in full, filtered, empty, moved and Markdown views. Keep the original
  native report and its hash-bound artifacts.

The pinned model handles START synchronously and lacks STOP/ERROR behavior.
Physical crypto, timing, IRQ/PPI, key protection, power and side-channel
qualification remain false. These public-vector checks cover the model and
guest buffer handling. See the [component profile and limits](https://github.com/Nitmi/sim-runner/blob/v0.16.0/docs/nrf52840-ecb.md).

The profile retains the 30 s host timeout, 1 MiB per capture file and 1024 MiB
Windows Job ceiling. Trace caps each raw model span at 16 KiB and each guest
span at 256 bytes. Distinguish host startup/run cost, warm file inspection,
and virtual simulation time when reporting performance.
