---
License: Copyright © 2026 Durham University, SHAREing Project, MIT Licensed
Creator: Emily Wilkinson
Contributors: Emily Wilkinson, Ananya Gangopadhyay
Summary: High-level assessment report template
---

# <img src='./images/logo.svg' width=90 style="vertical-align:middle" alt="SHAREing logo"/>SHAREing: High-level performance assessment of GROMACS

As recommended in the [pre-assessment](pre-assessment-report.md), the high-level assessment was performed by
Ananya Gangopadhyay between the 9th October 2026 and 30th November 2026.

For this analysis, only the GPU assessment is carried out on two different GPU testbeds: `gn004` and `gn005`. The [NVIDIA RTX 6000 PRO](https://www.nvidia.com/en-gb/products/workstations/professional-desktop-gpus/rtx-pro-6000/) can be configured using the [NVIDIA Multi-Instance GPU (MIG)](https://www.nvidia.com/en-gb/technologies/multi-instance-gpu/), to effectively split the device into a maximum of 7 instances that can be treated as "separate" GPUs. For this assessment, the following configurations were assessed:

- [x] [The full H100 on `gn004`](#2-gpu-performance-assessment-on-gn004)
- [x] [The full RTX 6000 PRO with MIG disabled](#3-gpu-performance-assessment-on-gn005-with-mig-disabled)
- [x] [One instance of an RTX 6000 PRO split into two instances with MIG](#3-gpu-performance-assessment-on-gn005-with-mig-disabled)
- [x] [One instance of an RTX 6000 PRO split into four instances with MIG](#3-gpu-performance-assessment-on-gn005-with-mig-disabled)

As noted in the [pre-assessment outcomes](pre-assessment-report.md#8-pre-assessment-outcome), assessments of I/O, intranode, and internode were not undertaken due to access limitation.

We provide brief explanations of the high-level metrics in their relevant sections. However, for a more detailed
description, please refer to Chapter 5 in
the [performance assessment guidebook](https://shareing-dri.github.io/assets/pdfs/perf_analysis_workbook_brief.pdf).

## Table of contents

- [SHAREing: High-level performance assessment of GROMACS](#shareing-high-level-performance-assessment-of-gromacs)
  - [Table of contents](#table-of-contents)
  - [1. Setup Details](#1-setup-details)
    - [1.1 Programming model](#11-programming-model)
    - [1.2 SLURM configuration](#12-slurm-configuration)
    - [1.3 Base input](#13-base-input)
  - [2. GPU-performance assessment on `gn004`](#2-gpu-performance-assessment-on-gn004)
  - [3. GPU-performance assessment on `gn005` with MIG disabled](#3-gpu-performance-assessment-on-gn005-with-mig-disabled)
  - [4. GPU-performance assessment on `gn005` split into two GPU instances](#4-gpu-performance-assessment-on-gn005-split-into-two-gpu-instances)
  - [5. GPU-performance assessment on `gn005` split into four GPU instances](#5-gpu-performance-assessment-on-gn005-split-into-four-gpu-instances)
  - [6. Summary](#6-summary)
  - [7. High-level GPU assessment outcome](#7-high-level-gpu-assessment-outcome)

## 1. Setup Details

The code was compiled on both testbeds as described in the [pre-assessment](pre-assessment-report.md#4-compiler-setup-and-optimisations).

### 1.1 Programming model

GROMACS requires `mpirun` to launch the `gmx` binary on a GPU. The GPU ID can be selected with the `-gpu_id` parameter. There is no preferred programming model (1 MPI rank per GPU etc.) provided in the benchmark documentation. As the testbeds only have one GPU each, only 1 MPI rank will be used.

### 1.2 SLURM configuration

To ensure minimal interference from other processes running on the system, the `hardwarelab-gpu` queue is used to submit the job and run it when it is up. On both testbeds, the following configuration was used:

```bash
#SBATCH --time=06:00:00
#SBATCH -p hardwarelab-gpu
#SBATCH -w gn004
#SBATCH --exclusive

# OpenMP usage is disabled
export OMP_NUM_THREADS=1
```

`gn005` is selected by setting the `-w` argument. Usage of OpenMP is disabled to ensure the performant sections of the code are executed on the GPU.

### 1.3 Base input

The input used is the benchmark file `benchPEP-h.tpr` as specified in the [pre-assessment](pre-assessment-report.md#22-fetch-and-run-benchmark). The command line arguments were set as follows to ensure a long runtime on the GPU:

```bash
gmx mdrun -s benchPEP-h.tpr -nsteps 40000 -resetstep 20000 -gpu_id 0 -pme gpu -update gpu -bonded gpu
```

## 2. GPU-performance assessment on `gn004`

For a high-level analysis of a single GPU's performance, we look for the floating-point operation rate compared to the
theoretical rate, $R^{GPU}_{theoretical}$ for the GPU. The theoretical rate for the H100 on the `gn004` node can be obtained from its [specifications](https://www.nvidia.com/en-sg/data-center/h100/).

The execution time of the benchmark was 3,390.96s, or approximately 56 minutes and 30 seconds. To obtain the GPU metrics, the [Nsight Compute](https://developer.nvidia.com/nsight-compute) tool (`ncu`) is utilised. However, due to the tool's notable overhead, the command line configuration of the benchmark was adjusted as follows:

```bash
ncu --target-processes all --metrics "regex:sm__sass_thread_inst_executed_op_fp\d\d_pred_on\.sum$" --csv --log-file gromacs-gpu-metrics.csv mpirun -n 1 gmx mdrun -s /benchPEP-h.tpr -nsteps 400 -gpu_id 0 -pme gpu -update gpu -bonded gpu
```

The total runtime of the configuration without profiling (via `/usr/bin/time`) was 64.34s. From the profiling with `ncu`, the following metrics were derived:

| Metric                                              |    # operations |
|:----------------------------------------------------|----------------:|
| `sm__sass_thread_inst_executed_op_fp16_pred_on.sum` |   4661640627645 |
| `sm__sass_thread_inst_executed_op_fp32_pred_on.sum` | 110318860771346 |
| `sm__sass_thread_inst_executed_op_fp64_pred_on.sum` |               0 |
| Total                                               | 114980501398991 |

To compute the score, we focus on the single precision (FP32) operations as it has the highest number of operations. The observed and theoretical floating point rates are:

| Metric                   | MFLOPS                                             |
|--------------------------|----------------------------------------------------|
| $R^{GPU}_{theoretrical}$ | 51,200,000             |
| $R^{GPU}_{observed}$     | $\frac{110,318,860.771}{64.34}=$ 1,714,623.26347 |

Based on these results, we determined that this software has a score
of $C^{GPU} = \frac{1,714,623.26347}{51,200,000}\approx$ 0.03348873561. As per the rubric, the metric is classified as
follows:

| Peak FLOPS proportion     | Description                                                                                                                                                             | Score                            |
|---------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------|
| $C_{GPU} \ge$ 0.8         | <span style="background-color: #0080005f">GPU performance does not require further analysis.</span>                                                                     |                                  |
| 0.8 $\gt C_{GPU} \ge$ 0.6 | <span style="background-color: #ffff005c">GPU performance may require further analysis as it may not be effectively using the hardware to its maximum potential.</span> |                                  |
| 0.6 $\gt C_{GPU}$         | <span style="background-color: #ff00004e">GPU performance requires in-depth analysis.</span>                                                                            | $C_{GPU} \approx$ 0.03403989038 |

This indicates the code and benchmark are not making satisfactory usage the H100's potential performance.

## 3. GPU-performance assessment on `gn005` with MIG disabled

For this assessment, the testbed's system administrator was asked to disable the MIG, allowing the entire GPU to be used. The theoretical rate for the RTX 6000 PRO on the `gn005` node can be obtained from its [specifications](https://www.nvidia.com/en-gb/products/workstations/professional-desktop-gpus/rtx-pro-6000/).

The runtime reported for the [benchmark](#13-base-input) was 2,970.64s or 49 minutes and 31 seconds (using the `/usr/bin/time`). The metrics for the GPU score were collected ith the same commands used for [`gn004`](#2-gpu-performance-assessment-on-gn004):

| Metric                                              |    # operations |
|:----------------------------------------------------|----------------:|
| `sm__sass_thread_inst_executed_op_fp16_pred_on.sum` |   4113073311686 |
| `sm__sass_thread_inst_executed_op_fp32_pred_on.sum` | 110329201696924 |
| `sm__sass_thread_inst_executed_op_fp64_pred_on.sum` |               0 |
| Total                                               | 114442275008610 |

The total runtime for the configuration without profiling was 55.81s (as reported by `/usr/bin/time`). Again focussing on the FP32 operations, the observed and theoretical floating point rates are:

| Metric                   | MFLOPS                                             |
|--------------------------|----------------------------------------------------|
| $R^{GPU}_{theoretrical}$ | 126,200,000               |
| $R^{GPU}_{observed}$     | $\frac{110329201.697}{55.81}=$ 1,976,871.55881 |

Based on these results, we determined that this software has a score
of $C^{GPU} = \frac{1,976,871.55881}{126,200,000}\approx$ 0.01566459238. As per the rubric, the metric is classified as
follows:

| Peak FLOPS proportion     | Description                                                                                                                                                             | Score                            |
|---------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------|
| $C_{GPU} \ge$ 0.8         | <span style="background-color: #0080005f">GPU performance does not require further analysis.</span>                                                                     |                                  |
| 0.8 $\gt C_{GPU} \ge$ 0.6 | <span style="background-color: #ffff005c">GPU performance may require further analysis as it may not be effectively using the hardware to its maximum potential.</span> |                                  |
| 0.6 $\gt C_{GPU}$         | <span style="background-color: #ff00004e">GPU performance requires in-depth analysis.</span>                                                                            | $C_{GPU} \approx$ 0.01566454876 |

As with the H100 on `gn004`, the code and benchmark does not make effective use of the performance capabilities of the full RTX 6000 PRO.

## 4. GPU-performance assessment on `gn005` split into two GPU instances

For this assessment, the testbed's system administrator was asked to split the RTX 6000 PRO into two instances with MIG. As the GPU is split into two, the theoretical rate for each instance is assumed to be half of that of a full RTX 6000 PRO.

The runtime reported for the [benchmark](#13-base-input) was 3,968s or 1 hour, 6 minutes and 8 seconds (as reported by the `/usr/bin/time`). The metrics for the GPU score were collected using the same commands used for the previous assessments:

| Metric                                              |    # operations |
|:----------------------------------------------------|----------------:|
| `sm__sass_thread_inst_executed_op_fp16_pred_on.sum` |   4113045431019 |
| `sm__sass_thread_inst_executed_op_fp32_pred_on.sum` | 110329161478132 |
| `sm__sass_thread_inst_executed_op_fp64_pred_on.sum` |               0 |
| Total                                               | 114442206909151 |

The total runtime for the configuration without profiling was 70.47s (as reported by `/usr/bin/time`). Again focussing on the FP32 operations, the observed and theoretical floating point rates are:

| Metric                   | MFLOPS                                             |
|--------------------------|----------------------------------------------------|
| $R^{GPU}_{theoretrical}$ | $\frac{126,200,000}{2}$ = 63,100,000               |
| $R^{GPU}_{observed}$     | $\frac{110329161.478}{70.47}$ = 1,565,907.73774 |

Based on these results, we determined that this software has a score
of $C^{GPU} = \frac{1,589,304.7792}{63,100,000}\approx$ 0.02481170944. As per the rubric, the metric is classified as
follows:

| Peak FLOPS proportion     | Description                                                                                                                                                             | Score                            |
|---------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------|
| $C_{GPU} \ge$ 0.8         | <span style="background-color: #0080005f">GPU performance does not require further analysis.</span>                                                                     |                                  |
| 0.8 $\gt C_{GPU} \ge$ 0.6 | <span style="background-color: #ffff005c">GPU performance may require further analysis as it may not be effectively using the hardware to its maximum potential.</span> |                                  |
| 0.6 $\gt C_{GPU}$         | <span style="background-color: #ff00004e">GPU performance requires in-depth analysis.</span>                                                                            | $C_{GPU} \approx$ 0.02481628744 |

As with the H100 on `gn004` and the full RTX 6000 PRO, the code and benchmark does not make effective use of the performance capabilities of half of the GPU.

## 5. GPU-performance assessment on `gn005` split into four GPU instances

For this assessment, the testbed's system administrator was asked to split the RTX 6000 PRO into four instances with MIG. As the GPU is split into four, the theoretical rate for each instance is assumed to be a quarter of that of a full RTX 6000 PRO.

The runtime reported for the [benchmark](#13-base-input) was 6,142s or 1 hour, 42 minutes and 22 seconds (as reported by the `/usr/bin/time`). The metrics for the GPU score were collected using the same commands used for the previous assessments:

| Metric                                              |    # operations |
|:----------------------------------------------------|----------------:|
| `sm__sass_thread_inst_executed_op_fp16_pred_on.sum` |   4113062133968 |
| `sm__sass_thread_inst_executed_op_fp32_pred_on.sum` | 110329314048630 |
| `sm__sass_thread_inst_executed_op_fp64_pred_on.sum` |               0 |
| Total                                               | 114442376182598 |

The total runtime for the configuration without profiling was 89.32s (as reported by `/usr/bin/time`). Again focussing on the FP32 operations, the observed and theoretical floating point rates are:

| Metric                   | MFLOPS                                             |
|--------------------------|----------------------------------------------------|
| $R^{GPU}_{theoretrical}$ | $\frac{126,200,000}{4}$ = 31,550,000               |
| $R^{GPU}_{observed}$     | $\frac{110329314.049}{89.32}$ = 1,235,213.99517 |

Based on these results, we determined that this software has a score
of $C^{GPU} = \frac{1,235,213.99517}{31,550,000}\approx$ 0.03915099826. As per the rubric, the metric is classified as
follows:

| Peak FLOPS proportion     | Description                                                                                                                                                             | Score                            |
|---------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------|
| $C_{GPU} \ge$ 0.8         | <span style="background-color: #0080005f">GPU performance does not require further analysis.</span>                                                                     |                                  |
| 0.8 $\gt C_{GPU} \ge$ 0.6 | <span style="background-color: #ffff005c">GPU performance may require further analysis as it may not be effectively using the hardware to its maximum potential.</span> |                                  |
| 0.6 $\gt C_{GPU}$         | <span style="background-color: #ff00004e">GPU performance requires in-depth analysis.</span>                                                                            | $C_{GPU} \approx$ 0.02481170944 |

As with the H100 on `gn004` and the full RTX 6000 PRO, the code and benchmark does not make effective use of the performance capabilities of half of the GPU.

## 6. Summary

The following table collates the results of all above sections.

| Result                                       | Score          | Metric result |
|----------------------------------------------|----------------|---------------|
| [H100](#2-gpu-performance-assessment-on-gn004)             | 0.03403989038 | 1,714,623.26347 MFLOPS        |
| [RTX 6000 PRO (MIG off)](#3-gpu-performance-assessment-on-gn005-with-mig-disabled) | 0.01566459238       | 1,976,871.55881 MFLOPS       |
| [RTX 6000 PRO (one of 2 instances)](#4-gpu-performance-assessment-on-gn005-split-into-two-gpu-instances) | 0.02481628744      | 1,565,907.73774 MFLOPS       |
| [RTX 6000 PRO (one of 4 instances)](#5-gpu-performance-assessment-on-gn005-split-into-four-gpu-instances) |  0.03915099826    | 1,235,213.99517 MFLOPS       |

<img src='images/summary.png' width=500 alt="Summary"/>

## 7. High-level GPU assessment outcome

The assessment of GROMACS with the `benchPEP.tpr` benchmark indicates low usage of the performance capabilities of both GPUs, and MIG configurations in the case of the RTX 6000 PRO. A low-level analysis of the code on all platforms can help identify the cause of this score.

Two caveats must, however, be noted. Firstly, while the PEP benchmark is suitable for the GPU ([as indicated here](https://www.mpinat.mpg.de/grubmueller/bench)), the benchmark was [previously analysed](https://www.mpinat.mpg.de/632182/bench.pdf) on a [GTX 1080](https://www.techpowerup.com/gpu-specs/geforce-gtx-1080.c2839) with CUDA 8.0, and may not be suitably large enough for modern versions of NVIDIA GPUs and CUDA. This is supported by then fact that the score improves when using only a quarter or half of the RTX 6000 PRO instead of the entire device. However, adjusting the benchmark or creating a more suitable configuration requires domain specific knowledge.

Secondly, the runs conducted for the GPU metric in terms of execution time were also limited due to the overhead resulting from using Nsight Compute. An alternative tool for collecting the metrics with lower overhead would allow for running the benchmark with a long execution time and create metrics that are more indicative of real usage.
