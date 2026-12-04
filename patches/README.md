# Patches

Edits made inside repositories that `make` fetches into `core-v-verif/` (and that this repository ignores). A fresh clone
does not have them, so apply them with `git apply` after `make` has cloned each repository.

The core on this branch is CV32E40P v1.8.3 (`360d272`, tag `cv32e40p_v1.8.3`), pinned in `core-v-verif/cv32e40p/sim/ExternalRepos.mk`.
It was tested with PULP off (`CFG=default`) through the directed, compliance and random tests, with the same results as
fcd5968. PULP on is not supported (Spike has no Xpulp instructions). The fcd5968 setup is on the branch this one was made from.

| Patch | Applies to | Where | What it does |
|---|---|---|---|
| `cv32e40p-v1.8.3/01-cv32e40p-v1.8.3-bhv.patch` | openhwgroup/cv32e40p `360d272` | `core-v-verif/core-v-cores/cv32e40p` | Simulation-only `bhv/` edits. Declares the tracer's `ovp_retire` event (needed to compile), the tracer trap ports and their wiring through `cv32e40p_top_i.core_i`, the core log's illegal-instruction print commented out. Nothing in `rtl/` |
| `cv32e40p-fcd5968/riscv-compliance-c21a2e86.patch` | riscv-compliance `c21a2e86` | `core-v-verif/cv32e40p/vendor_lib/riscv/riscv-compliance` | Adds `-march=rv32imc_zicsr_zifencei` to the compliance compile options (without it GCC rejects the CSR and `fence.i` instructions) |

`cv32e40p-fcd5968/cv32e40p-fcd5968-bhv.patch` is for the fcd5968 branch and does not apply here.

From the repository root:

```bash
make -C core-v-verif/cv32e40p/sim/uvmt clone_cv_core_rtl clone_compliance
git -C core-v-verif/core-v-cores/cv32e40p apply ../../../patches/cv32e40p-v1.8.3/01-cv32e40p-v1.8.3-bhv.patch
git -C core-v-verif/cv32e40p/vendor_lib/riscv/riscv-compliance apply ../../../../../patches/cv32e40p-fcd5968/riscv-compliance-c21a2e86.patch
```

A local v1.8.3 copy can be used instead of the pinned clone with `CV_CORE_PATH=<dir>` on every `make` command (`make` links
`core-v-cores/cv32e40p` to it, and `core-v-verif/core-v-cores/` must exist first).
