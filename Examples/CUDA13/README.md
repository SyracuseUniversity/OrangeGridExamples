# CUDA 13

Increasingly packages and libraries are written against the latest CUDA version,
[CUDA 13](https://docs.nvidia.com/cuda/cuda-toolkit-release-notes/index.html).
CUDA 13 requires NVIDIA kernel drivers from the R580 series or later. Some
OrangeGrid GPU nodes, including the H100s, already have such a driver, but others
do not yet.

Until the drivers can be upgraded there is a [compatibility
library](https://docs.nvidia.com/deploy/cuda-compatibility/latest/) that will
allow code needing CUDA 13 to run, however only on "Tesla" (data center) model
GPUs, which as of time of writing means the following GPUs in OrangeGrid:

  * NVIDIA A100 80GB PCIe
  * NVIDIA A40
  * NVIDIA L40S

The Quadro RTX 6000 nodes run an older driver that the compatibility library
does not support, so they cannot run CUDA 12 or 13 code until their drivers are
upgraded.


## Installing the library

It is first necessary to have a Conda environment set up, see the
[Python](../python) documentation for information on how to install Conda.

Once Conda is installed, create an environment for CUDA 13 and the compat library:

```bash
eval "$(${HOME}/miniconda3/bin/conda shell.bash hook)"

conda create -n cuda13
conda activate cuda13
conda install cuda
conda install cuda-compat
```

If you installed Conda somewhere other than `~/miniconda3`, adjust the first
line to match.


## Using the library

The compatibility library must be found before the system driver, and should
only be used on nodes whose driver is older than R580. Add the following to
the script your job runs, after activating the environment:

```bash
conda activate cuda13

DRIVER_MAJOR=$(nvidia-smi --query-gpu=driver_version --format=csv,noheader | head -1 | cut -d. -f1)
if [ "$DRIVER_MAJOR" -lt 580 ]; then
    export LD_LIBRARY_PATH="${CONDA_PREFIX}/cuda-compat:${LD_LIBRARY_PATH:-}"
fi
```

After that it should be possible to run packages needing CUDA 13 as well as
compile them using `nvcc`.


## Running on the cluster

Adding the following line to submit files will ensure that code is run on a
compatible GPU:

```
requirements = CUDACapability >= 8.0
```


---
Please email any questions or comments about this document to Research Computing at [researchcomputing@syr.edu](mailto:researchcomputing@syr.edu).
