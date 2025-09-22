To run the bioinformatics pipeline, a config file of the file paths and parameters are required:
* [Root directories](#Root-Directories)
* [Input](#Input)
* [Multiplex vs Singleplex](#Multiplex-vs-Singleplex)
  * [Multiplex](#Multiplex)
  * [Singleplex](#Singleplex)
* [References](#References)
* [Software](#Software)
* [Parameters](#Parameters)

Optional analysis post _SQANTI_ 
* [Additional filtering](#Additional-filtering)
* [CPAT](#CPAT)

<br>

> [!Note]
> Please see [here](https://github.com/SziKayLeung/LRPipeline/tree/dev_ont/ont_cDNA/input/config) for full examples of the config files. Most of the parameters are the same with the key difference to specify if the samples were singleplex or multiplex and if run across 1 or multiple flow cells. 

***

## Create your config file
Move into your wanted directory with ```cd <Path to project directory>```.

Set your config name in the format <name>.yaml, ideally config.yaml but it is set as a variable to avoid overwriting other configs you may have. Then make the config:

```
CONFIG_FILE=<name>.yaml
touch $CONFIG_FILE
echo 'export PROJECT_DIR=<Path to project directory>' >> $CONFIG_FILE
```

## Root Directories

- `export SCRIPT_ROOT`: path to the LRPipeline GitHub repository scripts (specifically, the ont_cDNA files) (see [here](https://github.com/SziKayLeung/LRPipeline/wiki/Installation-and-dependencies) for more information) 
- `export WKD_ROOT`: path to the root directory for output files generated from this pipeline
- `export META_ROOT`: path to the directory where the sample datasheet is uploaded (see [here](https://github.com/SziKayLeung/LRPipeline/wiki/Prepare-your-input-files) for more information) 
- `export LOGEN_ROOT`: path to the LOGen GitHub repository scripts (see [here](https://github.com/SziKayLeung/LRPipeline/wiki/Installation-and-dependencies) for more information) 

### Set up an output folder
```mkdir outputs```

```
echo 'export SCRIPT_ROOT=${PROJECT_DIR}/LRPipeline/ont_cDNA
export WKD_ROOT=${PROJECT_DIR}/outputs
export META_ROOT=${PROJECT_DIR}/inputs
export LOGEN_ROOT=${PROJECT_DIR}/LOGen' >> $CONFIG_FILE
```

<br>
 

## Experiment inputs

- `NAME`: output project name 
- `SAMPLESHEET`: path of the uploaded sample datasheet. Please see [here](https://github.com/SziKayLeung/LRPipeline/wiki/Prepare-your-input-files) for more information. 
- `numBatches`: number of flow cells used
- `numSamples`: number of samples sequenced across all flow cells 

```
echo 'export NAME=<Project name>
export SAMPLESHEET=${META_ROOT}/vignette_samplesheet.csv
export numBatches=<Number of batches>
export numSamples=<Number of samples>' >> $CONFIG_FILE
```


<br>


## Multiplexing settings
Sequencing data from a single flow cell can either come from one sample (not multiplexed) or multiple samples (multiplexed). You will need to state the type of experiment that has been done in your config, as different software is used in each scenario.

<br>
<p align="center">
<img src="https://github.com/user-attachments/assets/42b53968-53d2-491d-bf68-f325af4c5103" width="950" height="550">
</p>


### Singleplex (one sample per flow cell)

```
echo 'export MULTIPLEXING=FALSE
export MERGE_FASTQ=FALSE
export SEQUENCING=whole
export numSamples=1
export RAW_DIR=<Path to raw data files>' >> $CONFIG_FILE
```

### Multiplex (multiple samples per flow cell)
> [!Important] 
> Always set `MULTIPLEXING=TRUE`. The `DEMULTIPLEX=TRUE/FALSE` is key whether to perform de-multiplexing (TRUE) or not (FALSE).

#### Demultiplexed using minKNOW
```
echo 'export MULTIPLEXING=TRUE
export DEMULTIPLEX=FALSE
export DEMULTIPLEX_DIR=<Path to folder containing raw barcode files>
export MERGE_FASTQ=TRUE
export DEMULTIPLEX_SOFTWARE=Pychopper
export SEQUENCING=whole' >> $CONFIG_FILE
```
> [!Important] 
> Define the path to the folder with the files already demultiplexed into the corresponding barcodes, otherwise the script will not run correctly.

#### Not demultiplexed using minKNOW: Whole Transcriptome dataset
```
echo 'export MULTIPLEXING=TRUE
export DEMULTIPLEX=TRUE
export MERGE_FASTQ=TRUE
export DEMULTIPLEX_SOFTWARE=Pychopper
export DEMULTIPLEX_DIR=<Path to folder containing raw barcode files>
export SEQUENCING=whole' >> $CONFIG_FILE
```

#### Not demultiplexed using minKNOW: Targeted dataset
```
echo 'export MULTIPLEXING=TRUE
export DEMULTIPLEX=TRUE
export MERGE_FASTQ=TRUE
export DEMULTIPLEX_SOFTWARE=Porechop
export DEMULTIPLEX_DIR=<Path to folder containing raw barcode files>
export SEQUENCING=targeted' >> $CONFIG_FILE
```
> [!Warning] 
> The difference between this combination and the others is setting `DEMULTIPLEX_SOFTWARE=Porechop` and `SEQUENCING=targeted`.

For more details on setting the correct combinations and which arguments are required, please see [Experimental-design:-singleplex-multiplex](https://github.com/SziKayLeung/LRPipeline/wiki/Experimental-design:-singleplex-multiplex).

<br>
## Reference files

If you do not already have them, download the reference GTF file from [GENCODE](https://www.gencodegenes.org/) and the reference FASTA file from [UCSC](https://hgdownload.soe.ucsc.edu/downloads.html). Specify the downloaded paths in the config. 

### Download reference files for human and mouse:

Human reference files (GRCh38/hg38)
```
# Human GENCODE GTF: comprehensive gene annotation [CHR]
wget https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_48/gencode.v48.annotation.gtf.gz
gunzip gencode.v48.annotation.gtf.gz

# Human UCSC FASTA
wget https://hgdownload.soe.ucsc.edu/goldenPath/hg38/bigZips/hg38.fa.gz
gunzip hg38.fa.gz
``` 

Mouse reference files (GRCm39/mm39)
```
# Mouse GENCODE GTF: comprehensive gene annotation [CHR]
wget https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_mouse/release_M37/gencode.vM37.annotation.gtf.gz
gunzip gencode.vM37.annotation.gtf.gz

# Mouse UCSC FASTA
wget https://hgdownload.soe.ucsc.edu/goldenPath/mm39/bigZips/mm39.fa.gz
gunzip mm39.fa.gz
``` 

- `GENOME_GTF`: path to the reference gtf for alignment 
- `GENOME_FASTA`: path to the reference fasta for alignment

### Reference data filepaths

```
echo 'export GENOME_FASTA=<Path to references>/hg38.fa
export GENOME_GTF=<Path to references>/gencode.v48.annotation.gtf' >> $CONFIG_FILE
```


## Software 

Path to other third-party tools

<br>

```
echo '# Path to software root directory
export SOFTDIR=<Path to software directory>

# Porechop
export PORECHOP=${SCRIPT_ROOT}/utils/porechop-runner.py

# TranscriptClean
export TCLEAN=${SOFTDIR}/TranscriptClean/TranscriptClean.py
# SQANTI
export SQANTI3_DIR=${SOFTDIR}/SQANTI3
export SQANTI_JSON=${SCRIPT_ROOT}/utils/filter_adapted.json
CAGE_PEAK=$SQANTI3_DIR/data/ref_TSS_annotation/human.refTSS_v3.1.hg38.bed
POLYA=${SCRIPT_ROOT}/utils/mouse_and_human.polyA_motif.txt' >> $CONFIG_FILE
```

<br>


## Parameters

- ONT library kit
  - `ONTKit=LSK114`: ONT library kit used for library preparation (needed for pychopper) [options: PCS109,PCS110,PCS111,PCS114,LSK114,PCB111,PCB114]

- Iso-Seq collapse threshold: parameters for setting the distance for collapsing. See [here](https://isoseq.how/classification/isoseq-collapse.html) for more details. Note, the default parameters (given below) would be used if not specified in the config file 
  - `minalnidentity=0.95`: minimum alignment identity of the transcript to the reference transcript for it to be retained for collapsing
  - `minalncoverage=0.85`: minimum alignment coverage of the transcript to the reference transcript for it to be retained for collapsing
  - `maxfuzzyjunction=5`:  ignore mismatches or indels shorter than or equal to N for transcripts to be collapsed together
  -  `max5pdiff=100`: maximum allowed 5' difference if on same exon for transcripts to be collapsed together
  -  `max3pdiff=200`: maximum allowed 3' difference if on same exon for transcripts to be collapsed together 


```
echo 'export ONTKit=LSK114
export minalnidentity=0.95
export minalncoverage=0.85
export maxfuzzyjunction=0
export max5pdiff=100
export max3pdiff=200' >> $CONFIG_FILE
```


***


## Additional filtering
**by expression**
- `export nreads`: minimum number of reads detected for isoform to be retained 
- `export nsamples`: minimum number of samples detected for isoform to be retained 

**by monoexonic isoforms**
- `monoexonic=<0,1,2>`: level of filtering of monoexonic isoforms
  - `0`: no filtering of mono-exonic isoforms, keep all monoexonic isoforms (default)
  - `1`: filtering of mono-exonic isoforms that are classified as intergenic, genic intron, genic genomic
  - `2`: filtering of all mono-exonic isoforms except those classified as FSM

**by specific genes**
- `tgenesFile=<NA/tsv_file>`: keeping isoforms annotated to specific genes
  - `NA`: if not filtering by specific genes
  - `tsv_file`: path of tsv file listing gene names (i.e APP), no header

```
echo '# filtering expression (keep all isoforms with minimum 2 reads across any 2 samples)
export nreads=2
export nsamples=2

# monoexonic filtering (iltering of mono-exonic isoforms that are classified as intergenic, genic intron, genic genomic)
export monoexonic=1

# target genes for additional filtering (none)
export tgenesFile=NA' >> $CONFIG_FILE
```

## CPAT

Download the [pre-built CPAT hexamer tables and logit regression model](https://cpat.readthedocs.io/en/latest/#build-your-own-hexamer-table) from [here](https://sourceforge.net/projects/rna-cpat/files/prebuilt_models/) and specify the paths. 

> [!Important]
> Make sure to specify the hexamer table and model to the correct species of interest.

- `HEXAMER`: path to downloaded pre-built hexamer table
- `LOGITMODEL`: path to logit regression model

```
echo 'export HEXAMER=/lustre/projects/Research_Project-MRC148213/lsl693/references/CPAT/Human_Hexamer.tsv
export LOGITMODEL=/lustre/projects/Research_Project-MRC148213/lsl693/references/CPAT/Human_logitModel.RData' >> $CONFIG_FILE
```
