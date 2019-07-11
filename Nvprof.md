These are instructions for a nvprof helper script to collect GPU performance
data on Summit. 
It should be included while launching the application to collect the desired metrics.

e.g., `jsrun -n 768 -r 6 -a 1 -g 1 -c 7 -b rs ./nvprof_helper.sh ./xgc-es-cab`

The script can be configured to collect data on selected rank(s).

# nvprof_helper.sh 
[Download](./files/nvprof_helper.sh)
```bash
#!/bin/bash

PROFILE_RANK=0

# Choose suffix as needed.
# Baseline profile to highlight top kernels
# SUFFIX=timeline
SUFFIX=analysis

CURRENT_USER=$(whoami)
CURRENT_TIME=`date +%F-%T`
PROFILE_FILE="/gpfs/alpine/phy122/world-shared/nvprof/${PWD##*/}-${CURRENT_USER}-r${PMIX_RANK}-${CURRENT_TIME}-${SUFFIX}.nvprof"
METRICS_DIR=/gpfs/alpine/phy122/world-shared/gpumetrics

# Selected ranks 
# if [ "$PMIX_RANK" -eq 0 ] || [ "$PMIX_RANK" -eq 100 ] ; then
# Example: select one rank per 60 MPI ranks (10 nodes if 6 ranks/node)
# if [ "$(($PMIX_RANK % 60))" -eq 0 ] ; then

if [ $PMIX_RANK == $PROFILE_RANK ]; then
	# Uncomment only one of the following to collect desired data

	# Memory usage collection to visualize high memory watermark
    # nvidia-smi dmon -i 0 -o T -s umt --filename $METRICS_DIR/gpumetrics-cuda-${PWD##*/}-${CURRENT_USER}-r${PMIX_RANK}-${CURRENT_TIME}.log &
    # nvidia-smi --format=csv,noheader --filename=$METRICS_DIR/gpu1-mem-${CURRENT_USER}-r${PMIX_RANK}-${CURRENT_TIME}.csv --query-gpu=memory.used,utilization.memory -l 1 -i 1 &
	
	# Basic timeline profile
    # nvprof -o $PROFILE_FILE "$@"

	# Kernel analysis metrics (collect data for first kernel launch)
    nvprof --kernels :::1 --analysis-metrics -s -o $PROFILE_FILE "$@"

	# Selected metrics
    # nvprof -s --metrics flop_dp_efficiency,flop_sp_efficiency  -o $PROFILE_FILE "$@"

	# Selective/targeted profiling
    # nvprof --profile-from-start off -s -o $PROFILE_FILE-timeline "$@"
    # nvprof --profile-from-start off -s --analysis-metrics -o $PROFILE_FILE-analysis "$@"
    # nvprof --profile-from-start off -s --metrics flop_count_dp -o $PROFILE_FILE "$@"
    # nvprof --profile-from-start off -s --metrics dram_utilization,flop_dp_efficiency  -o $PROFILE_FILE "$@"
    # nvprof --profile-from-start off -s --aggregate-mode off --metrics flop_count_dp -o $PROFILE_FILE "$@"
    # nvprof --profile-from-start off --metrics flop_count_dp,flop_dp_efficiency,dram_read_bytes,dram_read_throughput -o $PROFILE_FILE "$@"
else
# Pass through: launch executable
"$@"
fi
```


## Tips
- Bug fix for nvprof crashes after Summit software upgrade. 
`jsrun nvprof --openmp-profiling off ./program`
