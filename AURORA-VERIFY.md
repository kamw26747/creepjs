# Aurora verification mirror (fork note)

This repository is a fork of [`abrahamjuliot/creepjs`](https://github.com/abrahamjuliot/CreepJS)
(`master`, upstream HEAD at fork time: `10aa6724cd...`; Page served from `docs/`).

It is used by the **Aurora Browser** project (`kamw26747/aurora-browser`, package
`com.polydact.browser`, an ungoogled-chromium based build) purely to run the
upstream CreepJS fingerprinting page against Aurora environment profiles
(default phone / default tablet / desktop emulation) on x64 Android emulators.

* The CreepJS source code and built page in `docs/` are **unmodified** from upstream.
* Original license (MIT, see `LICENSE`) and attribution are retained.
* No claim of being the official CreepJS deployment; the only official live
  site is https://abrahamjuliot.github.io/creepjs (see upstream `README.md`).
* Verification harness and captured results live in the Aurora repository on the
  `verify/creepjs` branch (`.github/verify/creepjs/`, `.github/workflows/creepjs-verify.yml`).
