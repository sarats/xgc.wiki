Please seee the instructions below to enable performance archiving for your experiments on Summit.

We are interested in collecting and analyzing performance data from production (and other) runs, 
potentially for uploading into the PACE tool for easier navigation and visualization. 

This requires that people include some scripts in their job scripts. 
The basic usage is of the form: 

``` 
  source /ccs/proj/phy122/camtimers/summit/pre_jsrun_env.summit 
 
  ... 
 
  /ccs/proj/phy122/camtimers/summit/pre_jsrun.summit -stdout <xgc output file name> 
 
  jsrun --rs_per_host 6 --nrs 192 -g 1 -a 1 -c 7 -b rs <xgc executable> >& <xgc output file name> 
 
  /ccs/proj/phy122/camtimers/summit/post_jsrun.summit -stdout <xgc output file name> 
 
for example: 
 
  source /ccs/proj/phy122/camtimers/summit/pre_jsrun_env.summit 
 
   ... 
 
   /ccs/proj/phy122/camtimers/summit/pre_jsrun.summit -stdout xgc-es-cab.log 
 
   jsrun --rs_per_host 6 --nrs 192 -g 1 -a 1 -c 7 -b rs ../BINS/xgc-es-cab >& xgc-es-cab.log 
 
   /ccs/proj/phy122/camtimers/summit/post_jsrun.summit -stdout xgc-es-cab.log 
```

## Notes 
 
a) pre_jsrun_env.summit is empty (though not for other system, e.g. pre_aprun_env.titan sets some 
MPICH environmentatl variables). It is recommended to include this prerun script as we may add 
something to it in the future. 
 
b) pre_jsrun.summit and post_jsrun.summit have a number of options, listed below. These options 
should be set the same for both calls. The defaults are reasonable, and the only required parameter is -
stdout (the default is xgc2.out, which is unlikely to ever be correct). 
 
```
#   -case <case name>                                                                                             
#   -stdout <standard output from application>                                                                    
#   -jobid <should be same as $LSB_JOBID>                                                                         
#   -user <should be same as $LOGNAME>                                                                            
#   -subdir <directory from which job script was submitted>                                                       
#   -rundir <run directory>                                                                                       
#   -save <TRUE|true|anything else>                                                                               
#   -archive <performance archive root directory>                                                                 
#   -sampling <sampling interval in seconds>                                                                      
#   -sample_script <script used to sample system status>                                                          
#   -outpe_num <profile_outpe_num setting>                                                                        
#   -flush_count <mon_flush_count setting>                                                                        
#   -nprocess <number of MPI processes>                                                                           
#   -est_remaining <TRUE|true|anything else>                                                                      
``` 
Defaults are 
```
set case = $LSB_JOBNAME 
set app_stdout = 'xgc2.out' 
set app_jobid = $LSB_JOBID 
set user = $LOGNAME 
set sub_dir = $LS_SUBCWD 
set run_dir = $LSB_OUTDIR 
set save_timing = 'TRUE' 
set save_timing_dir = '/gpfs/alpine/proj-shared/phy122' 
set sample_interval = 900 
set syslog_script = '/ccs/proj/phy122/camtimers/summit/xgc_syslog.summit' 
set outpe_num = 1 
set flush_count = 12 
set n_process = 0 
set est_remaining = 'FALSE' 
``` 
 
The only ones of any real utility for most users are: 
``` 
-sample_interval : if you want more or less checkpoint data  
 
-outpe_num : if you want per process output for more than just process 0 
 
-flush_count : if you want more or less timing checkpoint data. (Larger captures data more often; 
smaller captures data less often). 
 
- n_process : the script estimates the number of MPI processes, but if you provide this it will make the 
script operation a little more efficient/accurate. For summit this has little impact though. 
```

c) Use of these scripts ignores existing mon_in and perf_in (or the corresponding namelists in the input 
file). If existing mon_in and perf_in files are in the run directory, they are saved by pre_jsrun.summit and 
restored by post_jsrun.summit . 
 
d) Similar scripts exist for some of the other production systems, e.g. Cori, Edison, Theta, and Titan.  


