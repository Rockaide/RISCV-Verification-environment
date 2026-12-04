# Patches

Edits made inside repositories that `make` fetches into `core-v-verif/` (and that this repository ignores). A fresh clone
does not have them, so apply them with `git apply` after `make` has cloned each repository.

The core on this branch is fcd5968. CV32E40P v1.8.3 is on the branch `CV32E40P-v1.8.3-core`.

| Patch | Applies to | Where | What it does |
|---|---|---|---|
| `cv32e40p-fcd5968/cv32e40p-fcd5968-bhv.patch` | openhwgroup/cv32e40p `fcd5968` | `core-v-verif/core-v-cores/cv32e40p` | Simulation-only `bhv/` edits. The tracer's `ovp_retire` wait guarded by `ISS_IMPERAS` (without it the tracer blocks after the first retirement under Spike), tracer trap ports and their wiring in the wrapper, the core log's illegal-instruction print commented out. Nothing in `rtl/` |
| `cv32e40p-fcd5968/riscv-compliance-c21a2e86.patch` | riscv-compliance `c21a2e86` | `core-v-verif/cv32e40p/vendor_lib/riscv/riscv-compliance` | Adds `-march=rv32imc_zicsr_zifencei` to the compliance compile options (without it GCC rejects the CSR and `fence.i` instructions) |

From the repository root:

```bash
make -C core-v-verif/cv32e40p/sim/uvmt clone_cv_core_rtl clone_compliance
git -C core-v-verif/core-v-cores/cv32e40p apply ../../../patches/cv32e40p-fcd5968/cv32e40p-fcd5968-bhv.patch
git -C core-v-verif/cv32e40p/vendor_lib/riscv/riscv-compliance apply ../../../../../patches/cv32e40p-fcd5968/riscv-compliance-c21a2e86.patch
```
