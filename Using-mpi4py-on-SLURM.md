# Prerequisites
The simplest way to get mpi4py to work is to use the same conda module that you are using for your python environment to install mpi4py. This is easier than trying to get the conda libs to agree with the compiled openmpi modules that may also be available on your cluster.

```shell
[user@cluster ~]$ module avail
------------------------------------------ /usr/share/Modules/modulefiles -------------------------------------------

dot         module-git  module-info modules     null        use.own

------------------------------------------------- /etc/modulefiles --------------------------------------------------

anaconda2-4.4.0      beta-anaconda-4.4.0  beta-julia-0.6       cuda-latest          octave-4.2.1-mkl
anaconda2-latest     beta-cuDNN-5.1.3     beta-mpich-3.2       ic-latest            octave-4.3.0-mkl
beta-anaconda3-4.2.0 beta-gcc-5.2.0       beta-openmpi-2.0.1   mpi/mpich-x86_64     octave-4.3.0-repo
beta-anaconda-4.2.0  beta-julia-0.5.0     cuda-8.0             mpich-x86_64         openmpi-1.10.0
```

We'll be using the `beta-anaconda3-4.2.0` module for python 3. An analogous procedure may also work for python 2 Anaconda, but I haven't tried. If you don't see any Anaconda modules, first check that you are on the login node. If you are, then contact your system administrators.

We need to have installation privileges, so we need to clone the root conda environment into our own copy called `my_root`.

```shell
[user@cluster ~]$ module load beta-anaconda3-4.2.0
[user@cluster ~]$ conda create --name my_root --clone root
[user@cluster ~]$ source activate my_root
(my_root) [user@cluster ~]$ conda install mpi4py
```

# Writing a hello_mpi.py script

```shell
(my_root) [user@cluster ~]$ mkdir mpi4py
(my_root) [user@cluster ~]$ cd mpi4py
```

Within `~/mpi4py`, create the following `hello_mpi.py` script

```python
#!/usr/bin/env python
import os
from mpi4py import MPI

comm = MPI.COMM_WORLD
print("Hello! I'm rank %d running on node %s from %d running in total." % (comm.rank, os.uname()[1], comm.size))
comm.Barrier() # wait for sync here
```

# Writing a job submission script

Next to `hello_mpi.py`, create the following `hello_mpi.slurm` job submission script

```bash
#!/bin/bash
#SBATCH --job-name=hello_mpi
#SBATCH --time=0:02:00
#SBATCH --mem-per-cpu=1G
#SBATCH --ntasks=4

module purge
module load beta-anaconda3-4.2.0
source activate my_root

mpirun python hello_mpi.py
```

# Submitting the job

```shell
(my_root) [user@cluster mpi4py]$ sbatch hello_world.slurm
(my_root) [user@cluster mpi4py]$ cat slurm-275321.out 
Hello! I'm rank 0 running on node node-045.local from 4 running in total.
Hello! I'm rank 1 running on node node-045.local from 4 running in total.
Hello! I'm rank 2 running on node node-045.local from 4 running in total.
Hello! I'm rank 3 running on node node-045.local from 4 running in total.
```