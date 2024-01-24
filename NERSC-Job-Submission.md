## NERSC Jobs

NERSC maintains a fairly detailed set of documentation pages on how to submit jobs, monitor jobs, cluster resources, etc. which can be found here: https://docs.nersc.gov/jobs/

However it is a lot of information and can get fairly technical, so this page is designed to distill down some of that information to get a quick start for submitting jobs on Perlmutter.

NERSC uses [Slurm](https://slurm.schedmd.com/documentation.html) for cluster/resource management and job scheduling. Slurm is responsible for allocating resources to users, providing a framework for starting, executing and monitoring work on allocated resources and scheduling work for future execution [copied from NERSC docs]. So if you are familiar ith Slurm, then a lot of this will feel familiar.

Jobs are submitted to the queue using a job script that defines all the resources needed and the commands to run. Additionally, a compute node can be requested and used interactively with a shell similar to the login nodes.

When running jobs on NERSC (interactively or submitting to the queue) an account to charge the computing hours needs to be specified. The account is different for CPU-only and GPU jobs, and for DUNE they are the following: CPU: `dune` and GPU: `dune_g`

Futhermore, it is suggested to eventually look at the [NERSC best practices](https://docs.nersc.gov/jobs/best-practices/) page for how to effectively use NERSC and not slow down the system for everyone. But for learning and submitting only one to a few jobs at a time, you will be fine.

### Interactive Jobs

An interactive job gives you a shell on a compute node for the time requested and allows you to use the compute node as you would any login node. This is quite useful for debugging the environment and seeing if code will run or development when running small jobs (or infrequent jobs).

Request an interactive GPU session like so:
```salloc --nodes 1 --qos interactive --time XX:00:00 --constraint gpu --gpus 1 --account=dune_g```
Be sure to specify the time, which is requested as HH:MM:SS. In this example it requests a node with a GPU and charges the DUNE allocation for the hours. Additionally see the [larnd-sim example](https://github.com/lbl-neutrino/larnd-sim-example) for running interactively.

There are a mix of nodes with 40 GB and 80 GB GPUs available on Perlmutter and you may find the 40 GB GPU is not enough when running larnd-sim. To specifically request an 80 GB GPU node use the following constraint: `-C 'gpu&hbm80g'` (or as a long option `--constraint 'gpu&hbm80g'`).

Request an interactive CPU-only session like so:
```salloc --nodes 1 --qos interactive --time XX:00:00 --constraint cpu --account=dune```

See the [NERSC page on interactive jobs](https://docs.nersc.gov/jobs/interactive/) for more info.

### Job Scripts

The top-level [NERSC page on running jobs](https://docs.nersc.gov/jobs/) gives a good overview, but the following hopefully expands upon it and gives a more complete example. A job script starts out with a shell invocation (the she-bang) and a number of Slurm directives `#SBATCH` that define the resources for the job.

NERSC has a [page that can generate a basic job script](https://docs.nersc.gov/jobs/jobscript-generator/) for you that will simply submit another script (or executable) to the batch system. This script declares what resources the job needs and what commands or other scripts/executables to run.

As a simple/dummy example, I can get the NERSC script generator to output something like (which I've annotated):
```bash
#!/bin/bash

#Ask for one node
#SBATCH -N 1
#Need only cpu resources (no gpu)
#SBATCH -C cpu
#Submit to regular queue
#SBATCH -q regular
#Name of the job
#SBATCH -J ABC_TEST
#Charge to DUNE account
#SBATCH -A dune
#Ask for 2 hours of walltime
#SBATCH -t 2:00:0

# OpenMP settings:
export OMP_NUM_THREADS=1
export OMP_PLACES=threads
export OMP_PROC_BIND=spread

#run the application: 
srun -n 1 -c 256 --cpu_bind=cores /path/to/physics.sh --flags 123
```
This script will submit a job for one node that runs the `physics.sh` script with some flags using the regular queue and using the DUNE allocation.

Another example is below using the long form of the options but is otherwise very similar. See the top-level [NERSC page on running jobs](https://docs.nersc.gov/jobs/) for the list of options and their descriptions.
```bash
#!/bin/bash

#Need to request gpu resources
#SBATCH --constraint=gpu

#Submit to regular queue (also can try debug queue)
#SBATCH --qos=regular

#Name of the job
#SBATCH --job-name=ABC_TEST

#Charge to DUNE account
#SBATCH --account=dune

#Ask for 2 hours of walltime
#SBATCH --time=2:00:0

#Ask for one node (commonly passed to srun directly)
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=256
#SBATCH --gpus=4
#Not sure why the NERSC generator asks for all 256 even if
#only one thread is specified. Might be able to specify fewer.

#The above options are passed to the srun command

# Only needed if code uses OpenMP
# but also harmless to export
# OpenMP settings:
export OMP_NUM_THREADS=1
export OMP_PLACES=threads
export OMP_PROC_BIND=spread

#run the application
#the -o flag specifies a file to store the job output/log from SLURM
srun -o /path/to/job_log_output1.txt /path/to/physics.sh --flags 123

#can also run another job with different inputs on the same node
#these jobs will run in serial (make sure you ask for enough time)
srun -o /path/to/job_log_output2.txt /path/to/physics.sh --flags 456
```

Once the job script is ready, it can be sent to the queue using the `sbatch` command. It can be used with no command line options/flags which uses the directives in the script or default values.
```sbatch physics_job_script.sh```

You can also supply flags to the `sbatch` command to define/request resources. Values specified on the command line will take precedence or overwrite values specified in the script.
```sbatch --time=6:00:00 physics_job_script.sh```

One thing to note is that your script must be set to be executable (have executable permissions) for this to work. Otherwise you will get a `Permission denied` error from Slurm.

For developing and testing your code and job scripts to run on the compute nodes there is a specific queue (QOS) called `debug` that has a max runtime of 30 minutes, which is designed to test if jobs start running, environment, etc. This can be useful if the regular queue has a long wait time (and might have a lower charge factor). To specify the debug QOS: `--qos=debug`.

### File transfer / storage / scratch

Each user on Perlmutter has a large, temporary storage space called "scratch" that is optimized for file transfer and I/O. Your scratch space can be accessed with the environment variable `$SCRATCH` (or `$PSCRATCH`). Files in scratch not accessed for 8 weeks will be automatically purged, with a record left behind of the purged filenames (the file itself is lost); you can see these records using `ls $SCRATCH/.purged*`.

As a general best practice, users should do production runs from `$SCRATCH` instead of `$HOME`. `$HOME` is meant for permanent and relatively small storage, and it is not tuned to perform well for parallel jobs. `$HOME` is perfect for storing files such as source codes and shell scripts, etc. Additionally as part of the DUNE project there is a DUNE project space available to store files, code, etc. You can create a directory at `/global/cfs/projectdirs/dune/users/`.

`$SCRATCH` is meant for large and temporary storage. It is optimized for read and write operations, and is accessible from all Perlmutter compute nodes. `$SCRATCH` is perfect for staging data and performing parallel computations.

### Job monitoring

The [NERSC page on monitoring](https://docs.nersc.gov/jobs/monitoring/) is quite clear with all the options to monitor your jobs, and even how to login to the nodes where your jobs are running if needed. A few of the most common bits from the page are copied/paraphrased here.

Since NERSC uses SLURM, `squeue` is the base command for job monitoring and can be used as-is if you are already familiar. NERSC also has a wrapper around `squeue` called `sqs` that by default shows the status (and some additional info) about your jobs, and it accepts all the same flags as `squeue`.

As an optional directive when submitting jobs, an email alert can be setup to be sent when the job starts, ends, or fails. The `#SBATCH` options are the following:
```
#SBATCH --mail-type=begin,end,fail
#SBATCH --mail-user=user@domain.com
```

Jobs can be cancelled using the `scancel` command which kills job(s) based on the $JobID. The $JobID can be found using `sqs` or `squeue` (and some other methods) and then used to kill a job (or multiple) like so: `scancel $JobID1 $JobID2`