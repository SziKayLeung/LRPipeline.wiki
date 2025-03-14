### Table of Contents
* [Structure](#Structure)
* [Dependencies](#Dependencies)
* [Installation](#Installation)
* [How to run the pipeline on ISCA](#Installation)

<hr style="height:0.2px;border:none;color:#333;background-color:#333;">

### Structure
The Long-Read pipeline is developed to be user-friendly in allowing users to modify scripts and parameters as they see fit for their projects. As such, the pipeline consists primarily of two parts:

1. User-defined configuration file
2. Shell processing scripts 

> [!Note] 
> The processing scripts require the parameters and file paths listed in the configuration path and source commands in the function.sh

### Dependencies 

1. [Porechop](https://github.com/rrwick/Porechop) or [Pychopper](https://github.com/epi2me-labs/pychopper) - demultiplexing
2. [Cutadapt](https://cutadapt.readthedocs.io/en/stable/) - removing polyA tail
3. [Minimap2](https://lh3.github.io/minimap2/minimap2.html) - alignment to transcriptome
4. [Transcript Clean](https://github.com/mortazavilab/TranscriptClean?tab=readme-ov-file) - correction of aligned reads
5. [pbmm2](https://github.com/PacificBiosciences/pbmm2) - realignment to transcriptome
6. [isoseq3 collapse](https://isoseq.how/classification/isoseq-collapse.html) - collapse reads to transcripts and [custom scripts](https://github.com/SziKayLeung/LOGen) for extracting abundance per sample
7. [SQANTI3](https://github.com/ConesaLab/SQANTI3/tree/master) (>v5.0) - annotate transcripts 

#### Others  
- seqtk seq
- samtools
- htsbox samview
- picard

> [!IMPORTANT] 
> Only `Porechop`, `TranscriptClean` and `Sqanti` need to be manually installed, with the paths listed in the config file. Please refer to the respective GitHub pages for installation instructions. **All other packages and python-related libraries are installed on the lrp conda environment**.

#### Custom scripts from LOGen GitHub repo
See instructions (step 4-5) below for installation
- [subset_polyA_polyT.py](https://github.com/SziKayLeung/LOGen/blob/master/assist_ont_processing/subset_polyA_polyT.py): identify plus and minus reads from strings of As and Ts at the end and start of reads (only if running _porechop_). 
- [adapt_cupcake_to_ont.py](https://github.com/SziKayLeung/LOGen/blob/master/assist_ont_processing/adapt_cupcake_to_ont.py): generate `sample_id.csv` of the ONT raw reads sequenced per sample
- [demux_cupcake_collapse.py](https://github.com/SziKayLeung/LOGen/blob/master/assist_ont_processing/demux_cupcake_collapse.py): use the `read_stat.txt` file generated from _IsoSeq3 collapse_ and `sample_id.csv` to extract the transcript abundance per sample

### Installation
1. Install Anaconda or Miniconda. 
2. Clone this git repository into folder of choice:  
3. Create a conda environment using the lrp.conda_env.yml script available in the main FICLE folder:
```
git clone https://github.com/SziKayLeung/LOGen.git
cd LRPipeline
conda env create -f lrp.condaEnv.yml
source activate lrp
```
4. Clone LOGen github repository into folder of choice 
```
git clone https://github.com/SziKayLeung/LOGen.git
``` 
5. Copy the path of the LOGen github repository into the config file, for example
```
# config yaml
export LOGEN_ROOT=/lustre/projects/Research_Project-MRC148213/lsl693/scripts/LOGen
```

