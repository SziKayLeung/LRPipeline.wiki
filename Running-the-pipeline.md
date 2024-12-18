### Table of Contents
* [Structure](#Structure)
* [Dependencies](#Dependencies)
* [Installation](#Installation)

<hr style="height:0.2px;border:none;color:#333;background-color:#333;">

### Structure
The Long-Read pipeline is developed to be user-friendly in allowing users to modify scripts and parameters as they see fit for their projects. As such, the pipeline consists primarily of two parts:

1. User-defined configuration file
2. Shell processing scripts 

> [!Note] 
> The processing scripts require the parameters and file paths listed in the configuration path and source commands in the function.sh

### Dependencies 

1. [Porechop](https://github.com/rrwick/Porechop) - demultiplexing
2. [Cutadapt](https://cutadapt.readthedocs.io/en/stable/) - removing polyA tail
3. [Minimap2](https://lh3.github.io/minimap2/minimap2.html) - alignment to transcriptome
4. [Transcript Clean](https://github.com/mortazavilab/TranscriptClean?tab=readme-ov-file) - correction of aligned reads
5. [pbmm2](https://github.com/PacificBiosciences/pbmm2) - realignment to transcriptome
6. [isoseq3 collapse](https://isoseq.how/classification/isoseq-collapse.html) - collapse reads to transcripts
7. [SQANTI3](https://github.com/ConesaLab/SQANTI3/tree/master) (>v5.0) - annotate transcripts 

Others:  
- seqtk seq
- samtools
- htsbox samview
- picard

> [!IMPORTANT] 
> Only `Porechop`, `TranscriptClean` and `Sqanti` need to be manually installed, with the paths listed in the config file. Please refer to the respective GitHub pages for installation instructions. **All other packages and python-related libraries are installed on the lrp conda environment**.


### Installation
1. Install Anaconda or Miniconda. 
2. Clone the git repository into folder of choice:  
3. Create a conda environment using the lrp.conda_env.yml script available in the main FICLE folder:
```
git clone git@github.com:SziKayLeung/LRPipeline.git
cd LRPipeline
conda env create -f lrp.condaEnv.yml
source activate lrp
```
