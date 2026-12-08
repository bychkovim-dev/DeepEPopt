# DeepEPopt

DeepEPopt is the project repository for the MegaMoE optimization work. The `DeepEP/` submodule pins the DeepEP source used by the project.

## Checkout

```sh
git clone git@github.com:bychkovim-dev/DeepEPopt.git
cd DeepEPopt
git submodule update --init
git -C DeepEP submodule update --init third-party/shmem third-party/catlass
```

After pulling project changes, run `git submodule update --init` to check out the DeepEP revision recorded by the project. Build and runtime requirements are documented in [DeepEP](DeepEP/README.md).

## Benchmarking

[DeepEPbench](DeepEPbench/README.md) runs EP workload planning on CPU and launches the MegaMoE benchmark on Ascend. From the project root, check the benchmark setup without an NPU:

```sh
python DeepEPbench/bench.py ep-plan --deepep DeepEP -- --preset smoke
```
