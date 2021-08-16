# Pipeline operation
Once you have [installed the required software](https://github.com/alemenze/bact-builder/wiki/Software-Requirements), and assuming you have sufficient hardware power, you have several options for execution. 

## Local Execution
Local execution is for calling the pipeline on your local workstation. It is highly recommended to use the docker profile for executing locally to prevent requiring installation of each individual tool. To execute this workflow locally:
```bash
nextflow run alemenze/bact-builder --samplesheet ./samplesheet.csv -profile docker
```

## HPC Execution
In most cases, your local machine will have insufficient power to execute the full workflow. To accommodate this, most universities or pharmaceutical companies offer a High Performance Compute Cluster (HPC) as an alternative. As this was developed at [Rutgers RHBS](https://academichealth.rutgers.edu/), this was primarily run and tested on the [Amarel system](https://oarc.rutgers.edu/resources/amarel/). 

### Single node
Single node execution is akin to local execution, just taking advantage of your HPC's hardware increases. To perform this, you will either need to submit the job through slurm's [srun](https://slurm.schedmd.com/srun.html) or [sbatch](https://slurm.schedmd.com/sbatch.html)- if your HPC uses slurm as the workflow manager. Within either the srun command or your sbatch script, you can define the required hardware and time for your execution. For example:
```bash
sbatch bact-build-request.slurm
```

With the slurm request looking something like this (with request reflecting your requested node):
```bash
#!/bin/bash

#SBATCH --partition=my_partition            # Partition (job queue)
#SBATCH --job-name=cool-job-name          # Assign an short name to your job
#SBATCH --nodes=1                    # Number of nodes you require
#SBATCH --ntasks=1                   # Total # of tasks across all nodes
#SBATCH --cpus-per-task=40            # Cores per task (>1 if multithread tasks)
#SBATCH --mem=192000                   # Real memory (RAM) required (MB)
#SBATCH --time=5-00:00:00              # Total run time limit (HH:MM:SS)
#SBATCH --output=slurm.%N.%j.out     # STDOUT output file
#SBATCH --error=slurm.%N.%j.err      # STDERR output file (optional)

## Loading modules to use
module load java/11.0.5
module load singularity/3.5.2

## Actual script to run
nextflow run alemenze/bact-builder --samplesheet ./metadata.csv -profile slurm
```

Note how you do have to ensure you load both Java and Singularity. Most HPC environments have prescribed tools available to load, Java will allow Nextflow to operate and Singularity will allow Nextflow to pull the appropriate containers without having to install them all on the HPC. 

### Slurm configuration
As an alternative to single node execution, we have prebuilt a [slurm executor](https://www.nextflow.io/docs/latest/executor.html) within bact-builder. You will have to manually load your Java and Singularity modules prior to executing, but then Nextflow will automatically submit the jobs via slurm to your HPC. This will enable parallelization of different functions. 

Most HPC's will kick you off after a certain period of being logged in, so we recommend running Nextflow in the background as follows:
```bash
nohup nextflow -bg run alemenze/bact-builder --samplesheet ./metadata.csv -profile slurm --node_partition='my_partition' > output_log.txt
```
You can change the node partition to whatever you wish as long as you have access. Additionally, this will allow you to access the power of GPUs for guppy basecalling. If you are to use GPU acceleration for basecalling, you must ensure the GPU nodes you are using a compatible and have the required [CUDA](https://docs.nvidia.com/deploy/cuda-compatibility/) installed. In testing, we have been unable to make this work with AMD based cards to date, so it will require NVidia cards for now. 
To use GPUS:
```bash
nohup nextflow -bg run alemenze/bact-builder --samplesheet ./metadata.csv -profile slurm --node_partition='my_partiton' --gpu_active --gpus 1 --gpu_node_partition='gpu_partition' > output_log.txt
```

## Google Cloud
Another option for executing the pipeline if you lack sufficient local resources is via the cloud. This has been initially tested with [GCP](https://cloud.google.com/), but should be translatable to other services as well. 
```bash
nextflow run alemenze/bact-builder --samplesheet ./metadata.csv -profile google --google_bucket gs://bact-builder/output
```
**Note**
This will require you to have your [Google Cloud account set up for API access](https://cloud.google.com/life-sciences/docs/tutorials/nextflow), and you require a local json key in your environment
```bash
export GOOGLE_APPLICATION_CREDENTIALS=./key.json
```
