# Software Requirements
bact-builder is designed to be as turn-key as possible, with the only required software being [Nextflow](https://www.nextflow.io/) and your favorite container tool such as [Docker](https://www.docker.com/) or [Singularity](https://sylabs.io/singularity/). Thanks to this combination, each of the various tools that will be used will pull from public containers and avoid installation issues. 

As this is handled from the Nextflow workflow manager, it will require a POSIX environment- such as linux or macOS. 

Due to the large demand of the various software tools, we highly recommend you operate within an environment that has a minimum of 30 CPUs and 180 GB of RAM. Should you need to operate below these levels, you may need to customize the various steps configuration to meet the new caps. 