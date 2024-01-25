## NERSC Jobs

NERSC maintains a fairly detailed set of documentation pages on how to submit jobs, monitor jobs, cluster resources, etc. which can be found here: https://docs.nersc.gov/jobs/

However it is a lot of information and can get fairly technical, so this page is designed to distill down some of that information to get a quick start for submitting jobs on Perlmutter. This page is aimed at relatively small workflows and for developing code, it is not designed to run large scale production.

NERSC uses Slurm for cluster/resource management and job scheduling. [Slurm](https://slurm.schedmd.com/documentation.html) is responsible for allocating resources to users, providing a framework for starting, executing and monitoring work on allocated resources and scheduling work for future execution [copied from NERSC docs]. So if you are familiar with Slurm, then a lot of this will feel familiar.

Jobs are submitted to the queue using a job script that defines all the resources needed and the commands to run. Additionally, a compute node can be requested and used interactively with a shell similar to the login nodes.

When running jobs on NERSC (interactively or submitting to the queue) an account to charge the computing hours needs to be specified. The account is different for CPU-only and GPU jobs, and for DUNE they are the following: CPU: `dune` and GPU: `dune_g`

Jobs are submitted to different queues depending on the queue constraints and the user's desired outcomes. Each queue corresponds to a "Quality of Service" (QOS): Each queue has a different service level in terms of priority, run and submit limits, walltime limits, node-count limits, and cost. At NERSC, the terms "queue" and "QOS" are often used interchangeably [copied from NERSC docs].

Futhermore, it is suggested to also take a look at the [NERSC best practices](https://docs.nersc.gov/jobs/best-practices/) page for how to effectively use NERSC and not slow down the system for everyone.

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

The top-level [NERSC page on running jobs](https://docs.nersc.gov/jobs/) gives a good overview, but the following hopefully expands upon it and gives a more complete example. A job script starts out with a shell invocation (the [shebang](https://en.wikipedia.org/wiki/Shebang_(Unix))) and a number of Slurm directives `#SBATCH` that define the resources for the job. The NERSC docs list some of the most common options and the [Slurm documentation](https://slurm.schedmd.com/documentation.html) contains the full list, with a (maybe) [helpful summary page here](https://slurm.schedmd.com/pdfs/summary.pdf).

NERSC has a [page that can generate a basic job script](https://docs.nersc.gov/jobs/jobscript-generator/) for you that will simply submit another script (or executable) to the batch system. This script declares what resources the job needs and what commands or other scripts/executables to run. However the script generator assumes you need the entire node regardless of how many threads or GPUs you are actually using.

Generally NERSC recommends writing a seperate script for all the actual commands, code, simulation, etc. that you want to run compared to the script that submits the job. This way both scripts can be modified seperately and is more flexible.

One thing to note is that your script must be set to be executable (have executable permissions) for this to work. Otherwise you will get a `Permission denied` error from Slurm.

#### Shared Queue
For tasks that need a small amount of resources, e.g. 4 or fewer threads or 1 GPU, there is a shared queue that can be used rather than requesting an entire 256 core machine to run a single-threaded program.

Job scripts are submitted to the queue using the `sbatch` command. Here is an example of a job that only needs a single CPU thread and no GPU that uses the shared QOS:
```bash
#!/bin/bash
#Submit to shared queue
#SBATCH --qos=shared

#Only need CPU resources (no GPU)
#SBATCH --constraint=cpu

#Name of the job
#SBATCH --job-name PHYSICS_TEST

#Charge to DUNE account
#SBATCH --account=dune

#Request a max time of 4 hours
#SBATCH --time=4:00:00

#Need only a single node
#SBATCH --nodes=1

#Only running a single task
#SBATCH --ntasks=1

#Request 4 GB of memory
#SBATCH --mem=4GB

#Store job output information in a file
#SBATCH --output=/path/to/physics_job.log

#Script or commands to run
/path/to/physics.sh --flag 999
```

Once the job script is ready, it can be sent to the queue using the `sbatch` command. It can be used with no command line options/flags which uses the directives in the script or default values.
```sbatch physics_job_script.sh```

You can also supply flags to the `sbatch` command to define/request resources. Values specified on the command line will take precedence or overwrite values specified in the script.
```sbatch --time=6:00:00 physics_job_script.sh```

The same shared queue can be used to request GPU nodes, and should be used when only 1 or 2 GPUs are needed (e.g. a single larnd-sim run). The changes would be to set the constraint to GPU, define the number of GPUs needed, and set the account for the GPU allocation. For example:
```bash
#Need a GPU node
#SBATCH --constraint=gpu

#Request a single GPU
#SBATCH --gpus-per-task=1

#Change account to charge for GPUs
#SBATCH --account=dune_g
```

#### Regular Queue
The shared queue will work for most development tasks, but sometimes more power is needed (e.g. production) and the regular queue will allow for entire nodes to be exclusively requested. The following is an example pulled from the NERSC job script generator (which is annotated):
```bash
#!/bin/bash

#Ask for one node
#SBATCH -N 1

#Need only cpu resources (no gpu)
#SBATCH -C cpu

#Submit to regular queue
#SBATCH -q regular

#Name of the job
#SBATCH -J PHYSICS_TEST

#Charge to DUNE account
#SBATCH -A dune

#Ask for 2 hours of walltime
#SBATCH -t 2:00:0

# Only needed if code uses OpenMP
# but also harmless to export
# OpenMP settings:
export OMP_NUM_THREADS=1
export OMP_PLACES=threads
export OMP_PROC_BIND=spread

#run the application: 
srun -n 1 -c 256 --cpu_bind=cores /path/to/physics.sh --flags 123
```
This script will submit a job for one node (with all its resources) that runs the `physics.sh` script with some flags to the regular queue and using the DUNE allocation.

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

#can also run another job with different inputs
#these jobs will run in serial (make sure you ask for enough time)
srun -o /path/to/job_log_output2.txt /path/to/physics.sh --flags 456
```

#### Debug Queue

For developing and testing your code and if the job scripts will run on the compute nodes, there is a specific queue (QOS) called `debug` that has a max runtime of 30 minutes, which is designed to test if jobs start running, environment, etc. This can be useful if the regular queue has a long wait time (and might have a lower charge factor). To specify the debug QOS: `--qos=debug`.

### File transfer / storage / scratch

Each user on Perlmutter has a large, temporary storage space called "scratch" that is optimized for file transfer and I/O. Your scratch space can be accessed with the environment variable `$SCRATCH` (or `$PSCRATCH`). Files in scratch not accessed for 8 weeks will be automatically purged, with a record left behind of the purged filenames (the file itself is lost); you can see these records using `ls $SCRATCH/.purged*`.

As a general best practice, users should do production runs from `$SCRATCH` instead of `$HOME`. `$HOME` is meant for permanent and relatively small storage, and it is not tuned to perform well for parallel jobs. `$HOME` is perfect for storing files such as source codes and shell scripts, etc. Additionally as part of the DUNE project there is a DUNE project space available to store files, code, etc. You can create a directory at `/global/cfs/projectdirs/dune/users/`.

`$SCRATCH` is meant for large and temporary storage. It is optimized for read and write operations, and is accessible from all Perlmutter compute nodes. `$SCRATCH` is perfect for staging data and performing parallel computations.

### Job monitoring (and cancelling)

The [NERSC page on monitoring](https://docs.nersc.gov/jobs/monitoring/) is quite clear with all the options to monitor your jobs, and even how to login to the nodes where your jobs are running if needed. A few of the most common bits from the page are copied/paraphrased here.

Since NERSC uses SLURM, `squeue` is the base command for job monitoring and can be used as-is if you are already familiar. NERSC also has a wrapper around `squeue` called `sqs` that by default shows the status (and some additional info) about your jobs, and it accepts all the same flags as `squeue`.

As an optional directive when submitting jobs, an email alert can be setup to be sent when the job starts, ends, or fails. The `#SBATCH` options are the following:
```
#SBATCH --mail-type=begin,end,fail
#SBATCH --mail-user=user@domain.com
```

Jobs can be cancelled using the `scancel` command which kills job(s) based on the $JobID. The $JobID can be found using `sqs` or `squeue` (and some other methods) and then used to kill a job (or multiple) like so: `scancel $JobID1 $JobID2`