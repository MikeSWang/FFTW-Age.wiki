## Generic instructions

You should always check the site-specific guidance on running jobs for each HPC.


## Demo

The following Slurm job script generates FFTW wisdom files for a given transform type
in both forward and backward directions for a range of dimensions with a fixed ratio
amongst the 3-d dimensions.

```sh
#!/usr/bin/env bash

# @file fftw-age.sh
# @brief Run fftw-age in parallel.
#
# This defines a Slurm job named
#   ``fftw-age_${SCHEME}_dn${DELTAN}_r${RATIO}_mp${MPRANGE}``
# with
#   * ``--ntasks=<2*|MPRANGE|>``
#   * ``--cpus-per-task=<SLURM_CPUS_ON_NODE//SLURM_NTASKS>``
#
# @example In the example below:
#   * ``|MPRANGE|`` is (10 - 8 + 1) = 3;
#   * thus, `SLURM_NTASKS` is 2 * 3 = 6;
#   * `SLURM_CPUS_ON_NODE` is 12;
#   * thus, `SLURM_CPUS_PER_TASK` is 12 / 6 = 2.

#SBATCH --job-name=fftw-age_m_dn64_r121_mp8-10
#SBATCH --time=06:00:00
#SBATCH --ntasks=6
#SBATCH --cpus-per-task=2
#SBATCH --output=%x.%j.log

# Specify the path to `fftw-age`.
export EXE=<path-to-fftw-age>

# Specify FFTW planner flag/rigour.
export SCHEME=m  # measure: FFTW_MEASURE

# The following together specifies the transform dimensions.
# For each multiplier `mp` in `MPRANGE`, the transform sizes are
# (DELTAN * mp * RATIO_X, DELTAN * mp * RATIO_Y, DELTAN * mp * RATIO_Z).
export DELTAN=64

RATIO=121
export RATIO_X=${RATIO:0:1}  # i.e. 1
export RATIO_Y=${RATIO:1:1}  # i.e. 2
export RATIO_Z=${RATIO:2:1}  # i.e. 1

MPRANGE=$(seq 8 10)  # i.e. 8 9 10

# Define a single parallel task.
run_task () {
    local tdir_=$1  # transform direction
    local mp_=$2    # multiplier
    local nx_=$(($DELTAN * $mp_ * $RATIO_X))
    local ny_=$(($DELTAN * $mp_ * $RATIO_Y))
    local nz_=$(($DELTAN * $mp_ * $RATIO_Z))
    ${EXE} -r ${SCHEME} ${tdir_}-${nx_}x${ny_}x${nz_}
}

export -f run_task

# Run parallel tasks.
for mp in ${MPRANGE}; do
    for tdir in f b; do
        srun --unbuffered -n 1 -c ${SLURM_CPUS_PER_TASK} \
            bash -c "run_task ${tdir} ${mp}" &
    done
done
wait
```
