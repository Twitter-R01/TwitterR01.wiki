The Bridges-2 platform runs "Simple Linux Utility for Resource Management" (**SLURM**) workload manager to queue and prioritize job processing. SLURM is generally not required for performing basic system operations like copying or moving files, but SLURM should always be used when running other scripts or processes (e.g., Python) from Bridges _login nodes_ (e.g., login018.bridges.psc.edu). SLURM will then queue the job to run on one or more _compute nodes_. SLURM is not required if running jobs on a virtual machine (e.g., vm005.bridges.psc.edu), though this should generally be avoided because jobs on VMs will run substantially slower than on compute nodes. 

### Basics of SLURM and compute nodes
SLURM places jobs in a shared queue and runs them as _compute nodes_ become available. The queue is not necessarily handled on a first-come-first-served basis and several factors influence how long a job will take begin running. _How busy is the network?_ If many other users are running many jobs, the queue will be longer. _How many jobs are you running?_ If you have run many recent jobs or have many jobs in the queue, others' jobs may be prioritized. _How many nodes are requested?_ If your jobs requests multiple nodes to run, it will run faster but be in the queue longer than jobs that request only one node. In addition to multi-node jobs running faster, they provide a larger working memory (i.e., RAM) allocation. So, if your process requires a large amount of RAM to store data objects, then multiple nodes may be beneficial. 

To learn more about SLURM features, see the [SLURM Documentation](https://slurm.schedmd.com/documentation.html) and [command line option summary](https://slurm.schedmd.com/pdfs/summary.pdf). Also see the "Running Jobs" section of [Bridges User Guide](https://portal.xsede.org/psc-bridges) for a description of using SLURM on Bridges. 

Our current Bridges allocation is in the [Regular Memory partition](https://www.psc.edu/bridges/user-guide/system-configuration#RSM) which includes 752 nodes with each node having 14 cores (2.3-3.3 GHz) and 128GB RAM. 

#### An example SLURM job in _batch mode_
Create a batch file that contains the shell commands that you wish to run. For consistency, use the _.sb_ file extension when creating the file (e.g., _job_eg_1.sb_). The file should include a header that identifies SLURM runtime parameters (do include the "#" prefix on "#SBATCH" commands), for example:
```
#!/bin/bash

### number of nodes requested
#SBATCH -N 2

### partition requested (use "RM" for regular memory)
#SBATCH -p RM 

### maximum runtime (up to 48 hours)
#SBATCH -t 48:00:00 

### job name (limit to 8 characters)
#SBATCH -J job_eg_1 
```

Following that, include the shell commands using typical BASH language. For example:
```
echo Start time:
date +"%D %T"

module load python3/3.5.2_gcc_mkl
cd /home/jcolditz/twitter/RITHM/parser/
python3 parser.py -f /pylon5/be5fpap/jcolditz/parser_out/covid_ends/ends.par

echo End time:
date +"%D %T"
```

To queue the job navigate to the directory where the script is stored and type: 

`sbatch job_eg_1.sb` replacing _job_eg_1.sb_ with the name of your batch script. 

#### Monitoring job status
To check on the status of queued or running jobs, use the _squeue_ command and include the _-u_ parameter to find jobs that belong to you (or another user). For example `squeue -u jcolditz` will list any SLURM jobs initiated by _jcolditz_.
```
             JOBID PARTITION     NAME     USER ST       TIME  NODES NODELIST(REASON)
          00000003        RM job_eg_3 jcolditz PD       0:00      2 (Dependency)
          00000002        RM job_eg_2 jcolditz PD       0:00      1 (Priority)
          00000001        RM job_eg_1 jcolditz  R    2:29:17      2 r[639-640]
```

This indicates that _job_eg_1_ is currently running and that two additional jobs have status pending (i.e., ST = PD). 

#### Output logs for completed jobs
The SLURM batch job will print associated output to a _*.out_ file that includes the _JOBID_ in the name (e.g., _slurm-00000001.out_). This will be found in the directory where you started the job. 

