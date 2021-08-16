# FAQ
- What parameters can I change?
    - Any of the parameters you [see here](https://github.com/alemenze/bact-builder/wiki/Parameter-Breakdown)
- Why did you choose the parameters you chose?
    - Most of the parameters we chose based off of internal testing and for sake of automation. Often times we would ask a similar question of "Does changing my --max_length_diff to 1.3 instead of 1.1 change the output at all? *furious typing and executing commands* No it does not, but it allows a lot more of our assemblies to pass muster, lets go with that."
- The default parameters dont work for my organism, what can I do?
    - Change the parameters! We encourage tweaking of the parameters to best fit your organism of interest. When in doubt, it often is good to go back to the original tool's documentation to review what changing a parameter might do. 
- Will you continue to maintain this tool?
    - We plan to. Fortunately our lab will be frequently using this tool so it will be in our interest as well to regularly fix any issues we find and expand with new tools that help us out. 
- What about eukaryotes?
    - Well those are a bit trickier, but most likely not. With bacteria we only have to worry about one contig for an assembled genome, with eukaryotes it becomes unfeasible quickly. 

# Common Issues
### GPU Errors
I ran in to a host of GPU based issues when setting this up. A few of the things I learned to check for-
- Check that the GPU is NVidia
- Check that the GPU has compatible CUDA installed
- Check that the GPU node doesnt have smaller CPU/memory requirements than anticipated
- Try to get a non-preemptable node. This applies to the non-GPU routes as well but in our case we got preempted a lot on the demux steps

### Kraken Errors
We noticed that occasionally different HPC environments (or local environments) dont like particular Kraken database builds. We even upped our standard memory requirement to allow for some of the larger ones, but still it sometimes might throw an error while downloading. If this happens, download it manually and enter the database with the --kraken_db parameter. You can find a [good collection of them here.](https://benlangmead.github.io/aws-indexes/k2)