---
License: Copyright © 2026 Durham University, SHAREing Project, MIT Licensed
Creator: Andrew Naden
Contributors: Andrew Naden; Ananya Gangopadhyay
Summary: Pre-assessment report template document
---

# <img src='./images/logo.svg' width=90 style="vertical-align:middle" alt="SHAREing logo"/> SHAREing: Pre-assessment report of GROMACS

A test assessment of [GROMACS](https://www.gromacs.org/), version [2026.4](https://manual.gromacs.org/2026.4/release-notes/index.html) on GPU platforms using the [`benchPEP-h`](https://www.mpinat.mpg.de/benchPEP-h) benchmark provided by the [Max Planck Institute](https://www.mpinat.mpg.de/grubmueller/bench) benchmark. This assessment is performed by Ananya Gangopadhyay of Durham University between 2nd and 9th October 2026.

## Disclaimers

1. This report is not a commentary on code quality, but an indicator of the quality of the current SHAREing testing
   methodology as of 14th September 2026.
2. The pre-assessment is only a preliminary assessment of submission suitability and does not guarantee a full
   assessment. It will be provided to the submitter indicating if the full assessment will be undertaken or detail
   reasons for rejection.

## Table of contents

- [SHAREing: Pre-assessment report of GROMACS](#-shareing-pre-assessment-report-of-gromacs)
  - [Disclaimers](#disclaimers)
  - [Table of contents](#table-of-contents)
  - [2. Benchmark setup](#2-benchmark-setup)
    - [2.1 Fetch and build program](#21-fetch-and-build-program)
    - [2.2 Fetch and run benchmark](#22-fetch-and-run-benchmark)
    - [Reference architecture](#reference-architecture)
  - [3. Description of working environment](#3-description-of-working-environment)
    - [3.1 Hardware information](#31-hardware-information)
    - [3.2 Libraries and modules](#32-libraries-and-modules)
    - [3.3 Assessment tools](#33-assessment-tools)
  - [4. Compiler setup and optimisations](#4-compiler-setup-and-optimisations)
  - [5. Computational complexity and scaling](#5-computational-complexity-and-scaling)
  - [6. Memory, storage and I/O](#6-memory-storage-and-io)
  - [7. Additional comments from submitter](#7-additional-comments-from-submitter)
  - [8. Pre-assessment outcome](#8-pre-assessment-outcome)

## 2. Benchmark setup

### 2.1 Fetch and build program

The assessment is performed on version 2026.4 released on 2nd October 2026. It can be fetched as follows:

```bash
wget https://ftp.gromacs.org/gromacs/gromacs-2026.4.tar.gz
```

As per the [installation guide](https://manual.gromacs.org/2026.4/install-guide/index.html), the code can be compiled as follows:

```bash
tar xfz gromacs-2026.4.tar.gz
cd gromacs-2026.4
mkdir build
cd build
cmake .. -DGMX_BUILD_OWN_FFTW=ON -DREGRESSIONTEST_DOWNLOAD=ON
make
make check
sudo make install
source /usr/local/gromacs/bin/GMXRC
```

The installation can be varied for a given platform through CMake options. For example `-DGMX_MPI=on` and `-DGMX_GPU=CUDA` enable MPI and NVIDIA CUDA support respectively.

### 2.2 Fetch and run benchmark

The Max Planck Institute provides a [set of free GROMACS benchmarks](https://www.mpinat.mpg.de/grubmueller/bench). Of these, the `benchPEP-h` is recommended for benchmarking powerful GPUs. The benchmark can be downloaded as follows:

```bash
wget https://www.mpinat.mpg.de/benchPEP-h && mv benchPEP-h benchPEP-h.zip
unzip benchPEP-h
```

These steps will produce the `benchPEP-h.tpr` file which will be used as the input to the benchmark, with the additional arguments required for the GPU run:

```bash
gmx mdrun -s benchPEP-h.tpr -nsteps 4000 -resetstep 3000 -pme gpu -update gpu -bonded gpu
```

The [benchmark documentation](https://www.mpinat.mpg.de/632182/bench.pdf) includes examples of different command line arguments to vary the configuration of the run. The documentation does not include an example output.

### Reference architecture

[Reference benchmark results](https://www.mpinat.mpg.de/632182/bench.pdf) are provided for [GROMACS 2018](https://manual.gromacs.org/documentation/2018/download.html) on a single-node system containing [Intel E3-1240v6](https://www.intel.com/content/www/us/en/products/sku/97469/intel-xeon-processor-e31240-v6-8m-cache-3-70-ghz/specifications.html), using 4 cores on one socket, and using an [NVIDIA GTX 1080 GPU](https://www.nvidia.com/content/geforce-gtx/GTX_1080_User_Guide.pdf) with [CUDA 8.0](https://developer.nvidia.com/cuda-80-ga2-download-archive).

## 3. Description of working environment

The benchmark is to be executed on two different testbeds containing the NVIDIA H100 and NVIDIA RTX Pro 8000 GPUs, accessed via [DiRAC's COSMA facilities](https://cosma.readthedocs.io/en/latest/index.html) at Durham University, to assess their performance for a typical Molecular Dynamics simulation.

### 3.1 Hardware information

The [H100 testbed on COSMA](https://cosma.readthedocs.io/en/latest/nvidiagpu.html#gh200-shareing) is on 1 node, `gn004`. This is accessible via `ssh` from 08:00 to 19:00 UK time and via SLURM on the `hardwarelab-gpu` partition outside those hours. It has the following specifications, corroborated with `cat /proc/cpuinfo`, `lscpu` and `nvidia-smi`:

| Specification               | Details                                                                              |
| --------------------------- | ------------------------------------------------------------------------------------ |
| Processor | 2 $\times$ [Intel Xeon Gold 6530 32-core Processors](https://www.intel.com/content/www/us/en/products/sku/237249/intel-xeon-gold-6530-processor-160m-cache-2-10-ghz/specifications.html) |
| Clock speed / CPU           | Base: 2100 MHz; Boost: 4000 MHz                                                      |
| Sockets / node              | 2                                                                                    |
| Cores / socket              | 32                                                                                   |
| NUMA domains / node       | 4                                                                                    |
| Cache                       | 2MiB L1i/3MiB L1d / core, 128MiB L2 / core and 320MiB L3 Cache size / processor    |
| RAM / node                  | 510GB                                                                           |
| GPUs / node | 1 $\times$ [NVIDIA H100 GPU](https://resources.nvidia.com/en-us-hopper-architecture/nvidia-h100-tensor-c) |

The [RTX PRO 6000 testbed on COSMA](https://cosma.readthedocs.io/en/latest/nvidiagpu.html#rtx-pro-6000) is on 1 node, `gn005`. This is also accessible via `ssh` from 08:00 to 19:00 UK time and via SLURM on the `hardwarelab-gpu` partition outside those hours. It has the following specifications, corroborated with `cat /proc/cpuinfo`, `lscpu` and `nvidia-smi`:

| Specification               | Details                                                                              |
| --------------------------- | ------------------------------------------------------------------------------------ |
| Processor | 2 $\times$ [128-core AMD EPYC 9745 (Turin) Processor](https://www.amd.com/en/products/processors/server/epyc/9005-series/amd-epyc-9745.html) |
| Clock speed / CPU           | Base: 2400 MHz; Boost: 3700 MHz                                                      |
| Sockets / node              | 2                                                                                    |
| Cores / socket              | 128                                                                                   |
| NUMA domains / node       | 8                                                                                    |
| Cache                       | 8MiB L1i/12MiB L1d / core, 256MiB L2 / core and 512MiB L3 Cache size / processor    |
| Simultaneous Multithreading | 2 threads / core                                                                     |
| RAM / node                  | 2.3TB                                                                           |
| GPUs / node | 1 $\times$ [NVIDIA RTX PRO 6000 Blackwell Server Edition](https://www.nvidia.com/en-gb/data-center/rtx-pro-6000-blackwell-server-edition/) |

### 3.2 Libraries and modules

On both testbeds, the [NVIDIA HPC SDK](https://developer.nvidia.com/hpc-sdk) is required for the compilers, MPI and numerical libraries. The latest version available on COSMA is version [26.9](https://developer.nvidia.com/hpc-sdk/releases/26.9). This is loaded as follows, and is the only configuration required for compiling and running the code:

```bash
module load nvhpc/26.9
```

### 3.3 Assessment tools

The following tools are required for the pre-assessment and high-level assessments for this benchmark:

1. Pre-assessment:
    - `/usr/bin/time` for measuring runtime and memory usage. Runtime is also reported by the code itself (more information [below](#6-memory-storage-and-io))
    - [`nvidia-smi`](https://developer.nvidia.com/system-management-interface) for basic GPU information
    - While `darshan` is required for I/O, it is not available on either of the testbeds. Study of the I/O is therefore excluded from this assessment.

2. High-level assessment:
    - [Nsight Compute (`ncu`)](https://developer.nvidia.com/nsight-compute) for collecting GPU performance metrics

## 4. Compiler setup and optimisations

To compile GROMACS for execution on a GPU, after referring to the [installation guide](https://manual.gromacs.org/current/install-guide/index.html), the following CMake settings were used:

```bash
cmake -S . -B build-cuda -DCMAKE_INSTALL_PREFIX=$INSTALLDIR -DGMX_BUILD_OWN_FFTW=ON -DREGRESSIONTEST_DOWNLOAD=OFF -DGMX_GPU=CUDA -DGMX_SIMD=AVX_512
cmake --build build-cuda -j 8
cmake --install build-cuda
source $INSTALLDIR/bin/GMXRC
```

The code was compiled on the `cosma8` login node, after loading the `nvhpc` module. The `-DGMX_SIMD=AVX_512` was added after a preliminary run as GROMACS indicated that the setting would be suitable for both architectures. The compiled code with the benchmark ran on both testbeds successfully.

## 5. Computational complexity and scaling

The only parameter that can be varied for the benchmark via command line is the `-nsteps` value to change the number of simulation iterations. The benchmark has a fixed number of atoms, time step size etc. To change these values, a different benchmark must be used, or the `.tpr` must be altered. As this requires domain specific knowledge, it would be not be addressed in this iteration of the assessment. Furthermore, as the testbeds each only have one GPU available, it would not be possible to do a strong or weak scaling analysis.

## 6. Memory, storage and I/O

There is no information on memory, storage and I/O provided in the [benchmark](https://www.mpinat.mpg.de/grubmueller/bench) [documentation](https://www.mpinat.mpg.de/632182/bench.pdf) to use as a basis of comparison. The following information was collected from an interactive run of the benchmark on the `gn005` node with:

```bash
OMP_NUM_THREADS=1 /usr/bin/time -v mpirun -n 1 gmx mdrun -s benchPEP-h.tpr -nsteps 40000 -resetstep 20000 -gpu_id 0 -pme gpu -update gpu -bonded gpu
```

The total wall time for the run was 3190.87s, with the `MaxRSS` at 7266904kB or 7.27GB. The run of the benchmarks creates the following 5 files are written out (with their respective sizes via `du -sh *`) totalling 991.06MB:

```txt
463M    confout.gro
28K     ener.edr
37K     md.log
264M    state.cpt
264M    state_prev.cpt
```

The run also writes out configuration information (number of GPUs, OpenMP threads etc.) and the final wall time to console output. This is also included in the in main `md.log` file, which has more detailed information on the benchmark parameters, averaged simulation results such as energy values etc.

## 7. Additional comments from submitter

Not applicable.

## 8. Pre-assessment outcome

The program is suitable to proceed to a high-level assessment for GPUs. An I/O assessment cannot be undertaken as a required tool like `darshan` is not available on the testbeds. The internode and intranode analysis also cannot be undertaken in this iteration of the assessment due to limited access to multiple GPUs. Furthermore, scaling the problem size requires domain knowledge.
