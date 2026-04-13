# Holyoke Computing Cluster

## Introduction

The Holyoke computational cluster is a network of scientific computing resources in the greater Boston area. Users may run computational jobs on all nodes within the cluster. The network is structured so that individuals who contributed computational resources obtain priority use of those resources.

The Laboratory of Computational Physiology contributed 4 nodes to the public cluster [node309–node312]. LCP members have priority access to these nodes, but they may be shared with other investigators when unused.

---

## Account Creation

Request access at: https://eofe1.mit.edu/request_account

After account creation, log in via SSH:

```bash
ssh username@eofe1.mit.edu
```

For difficulties with account creation, contact **Engaging Admin**: engaging@techsquare.com

---

## Contributing Nodes to the Cluster

If you are interested in contributing nodes to the cluster, contact Christopher N. Hill: cwhill@csail.mit.edu

---

## Storage

There are three classes of storage on Engaging:

1. **Home directory** — not suitable for large datasets, small quota
2. `/nobackup1/$USER` — Lustre filesystem, good for parallel I/O
3. `/pool001/$USER` — NFS filesystem, good alternative to option 2

---

## Computational Modules

To see all available modules:

```bash
module avail
```

This outputs a list of available software. For example, available Python versions include:

```
engaging/python/2.7.11
engaging/python/2.7.12
engaging/python/3.5.0
engaging/python/3.5.1
engaging/python/3.6.0
```

To load a module:

```bash
module load engaging/python/3.5.1
```

---

## Cluster management (SLURM)

The cluster uses **SLURM** for submitting and monitoring jobs. A useful tutorial: http://www.tchpc.tcd.ie/node/74

---

## Example SLURM file: example.sh

```bash
#!/bin/sh

#SBATCH -N 1                          # NUMBER OF NODES
#SBATCH --exclusive                   # Reserving for exclusive use
#SBATCH -J test_job_mmg               # Job name
#SBATCH --output=job.out              # stdout
#SBATCH --error=job.err               # stderr
#SBATCH --mem=25000                   # Memory in MB
#SBATCH --partition=sched_mit_rgmark  # LCP partition (nodes 309-312)
#SBATCH --gres=gpu:1                  # Request GPU
#SBATCH --mail-type=FAIL              # Email on failure
#SBATCH --mail-user=your@email.com    # Your email
#SBATCH --time=11:00:00               # Max runtime (hh:mm:ss)

module load engaging/jdk/1.8.0_25
module add cuda75
module add engaging/OpenBLAS/0.2.14
module add engaging/torch

th train.lua -data_dir data/tinyshakespeare/ -rnn_size 512 -num_layers 2 -dropout 0.5
```

---

## Running and monitoring jobs

```bash
# Submit a job
sbatch example.sh

# Monitor your jobs
squeue -u $USERNAME

# See all running jobs
squeue -a

# See reserved nodes
sinfo -T

# See nodes in a partition
sinfo -p sched_rgmark

# Launch an interactive session (1 node, 16 cores, exclusive)
salloc -N 1 -n 16 -p sched_system_all --time=1:00:00 --exclusive

# Request a node with GPU
salloc --gres=gpu:1 -N 1 -n 16 -p sched_system_all --time=1:00:00 --exclusive
```

---

## Accessing node information

```bash
# Info on all nodes
sinfo

# Info on LCP nodes (309-312)
scontrol show node node[309-312]
```