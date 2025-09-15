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

## Root Directories

- `export SCRIPT_ROOT`: path to the LRPipeline GitHub repository scripts (see [here](https://github.com/SziKayLeung/LRPipeline/wiki/Installation-and-dependencies) for more information) 
- `export WKD_ROOT`: path to the root directory for output files generated from this pipeline
- `export META_ROOT`: path to the directory where the sample datasheet is uploaded (see [here](https://github.com/SziKayLeung/LRPipeline/wiki/Prepare-your-input-files) for more information) 
- `export LOGEN_ROOT`: path to the LOGen GitHub repository scripts (see [here](https://github.com/SziKayLeung/LRPipeline/wiki/Installation-and-dependencies) for more information) 

```
# example from downloading vignette whole transcriptome, 1 sample 1 flow cell
export SCRIPT_ROOT=<full_path>/LRPipeline/ont_cDNA
export WKD_ROOT=<vignette_downloaded_full_path>/Whole_Transcriptome/1_sample_1_flowcell/output
export META_ROOT=<vignette_downloaded_full_path>/Whole_Transcriptome/1_sample_1_flowcell/input/metadata
export LOGEN_ROOT=full_path>/LOGen
```

<br>
 
## Input

- `export NAME`: output project name 
- `export SAMPLESHEET`: path of the uploaded sample datasheet. Please see [here](https://github.com/SziKayLeung/LRPipeline/wiki/Prepare-your-input-files) for more information. 
- `export numBatches`: number of flow cells used
- `export numSamples`: number of samples sequenced across all flow cells 

```
export NAME=mousePilot
export SAMPLESHEET=${META_ROOT}/vignette_samplesheet.csv
export numBatches=1
export numSamples=1
```

<br>

## Multiplex vs Singleplex

-  `export MULTIPEXING=<TRUE><FALSE>` to specify whether multiplexing was performed
    - `TRUE` if more than one sample was sequenced on one flow cell
    - `FALSE` if only one sample sequenced on one flow cell 

- `export MERGE_FASTQ=<TRUE><FALSE>` to specify whether to merge the fastq files in the input folders. Basecalled output directly from MinKNOW is typically not merged (i.e. multiple fastq files for each sample) and would therefore needing merging (`MERGE_FASTQ = TRUE`). See [here](https://github.com/SziKayLeung/LRPipeline/wiki/Prepare-your-input-files) for more details. 
  - `FALSE`: FASTQ files are basecalled and merged for each sample
  - `TRUE`: FASTQ files are not merged for each sample 

> [!Tip]
> For more details on setting the correct combinations and which arguments are required, please see [Experimental-design:-singleplex-multiplex](https://github.com/SziKayLeung/LRPipeline/wiki/Experimental-design:-singleplex-multiplex).

### Multiplex
If multiplexing is performed (i.e. `export MULTIPEXING=TRUE`), specify the below variables: 

-  `export DEMULTIPEX=<TRUE><FALSE>` to specify whether demultiplexing is required. Basecalled output directly from MinKNOW is typically already demultiplexed if using standard ONT barcodes and would therefore not require demultiplexing (`export DEMULTIPEX = FALSE`). See [here](https://github.com/SziKayLeung/LRPipeline/wiki/Prepare-your-input-files) for more details. 

-  `export DEMULTIPLEX_DIR`: paths of the common parent directory of basecalled FASTQ files for each flow cell if `DEMULTIPLEX=TRUE`. The subfolders (e.g., Batch1, Batch2) should be placed inside this common parent directory. Please see [here](https://github.com/SziKayLeung/LRPipeline/wiki/Prepare-your-input-files) for more information.

- `export DEMULTIPLEX_SOFTWARE=<Porechop><Pychopper>`

- `export SEQUENCING=<targeted><whole>` to specify which tool to use for de-multiplexing 
  - `targeted`: a panel genes were enriched for sequencing, run *porechop*
  - `whole`: whole transcriptome profiling, run *pychopper*  

Below is the typical configuration for a project where whole transcriptome sequencing was performed where multiple samples were sequenced across 1 flow cell, and the demultiplexing has already been performed.  

```
# example from downloading vignette whole transcriptome, multiple sample 1 flow cell
export MULTIPLEXING=TRUE
export DEMULTIPLEX=FALSE
export DEMULTIPLEX_DIR=(<vignette_downloaded_full_path>/Whole_Transcriptome/multiple_sample_1_flowcell/input/data) 
export DEMULTIPLEX_SOFTWARE=Pychopper
export SEQUENCING=whole
export MERGE_FASTQ=TRUE
```

### Singleplex

If singleplexing is performed (i.e. `export MULTIPEXING=FALSE`), specify the below variable: 

-  `export RAW_ROOT_DIR`: path of basecalled FASTQ files for each flow cell 

```
# example from downloading vignette whole transcriptome, 1 sample 1 flow cell
export MULTIPLEXING=FALSE
export RAW_ROOT_DIR=(<vignette_downloaded_full_path>/Whole_Transcriptome/1_sample_1_flowcell/input/data/mouse_pilot/fastq_pass) 
export MERGE_FASTQ=TRUE
```

<br>


## References

Download the reference GTF file from [GENCODE](https://www.gencodegenes.org/) and the reference FASTA file from [UCSC](https://hgdownload.soe.ucsc.edu/downloads.html). Specify the downloaded paths in the config. 

<details>
<summary>Download reference files for human and mouse</summary>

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
</details>

- `export GENOME_GTF`: path to the reference gtf for alignment 
- `export GENOME_FASTA`: path to the reference fasta for alignment

```
## Reference data filepaths
export GENOME_FASTA=<vignette_downloaded_full_path>/References/Genome/mouse/mm10.fa
export GENOME_GTF=<vignette_downloaded_full_path>/References/Genome/mouse/gencode.vM22.annotation.gtf
```

<br>

## Software 

Full path to other third-party tools. See [here](https://github.com/SziKayLeung/LRPipeline/wiki/Installation-and-dependencies) for more details on installation and dependencies.

```
# TranscriptClean
export TRANSCRIPTCLEAN_DIR=<full_path>/TranscriptClean

# SQANTI
export SQANTI3_DIR=<<full_path>/SQANTI3
```

<br>

## Parameters

- ONT library kit
  - `export ONTKit=LSK114`: ONT library kit used for library preparation (needed for pychopper) [options: PCS109,PCS110,PCS111,PCS114,LSK114,PCB111,PCB114]

- Iso-Seq collapse threshold: parameters for setting the distance for collapsing. See [here](https://isoseq.how/classification/isoseq-collapse.html) for more details. Note, the default parameters (given below) would be used if not specified in the config file 
  - `minalnidentity=0.95`: minimum alignment identity of the transcript to the reference transcript for it to be retained for collapsing
  - `minalncoverage=0.85`: minimum alignment coverage of the transcript to the reference transcript for it to be retained for collapsing
  - `maxfuzzyjunction=5`:  ignore mismatches or indels shorter than or equal to N for transcripts to be collapsed together
  -  `max5pdiff=100`: maximum allowed 5' difference if on same exon for transcripts to be collapsed together
  -  `max3pdiff=200`: maximum allowed 3' difference if on same exon for transcripts to be collapsed together 


```
ONTKit=LSK114
minalnidentity=0.95
minalncoverage=0.85
maxfuzzyjunction=0
max5pdiff=100
max3pdiff=200
```


***


## Additional filtering
**by expression**
- `export nreads`: minimum number of reads detected for isoform to be retained 
- `export nsamples`: minimum number of samples detected for isoform to be retained 

**by monoexonic isoforms**
- `export monoexonic=<0,1,2>`: level of filtering of monoexonic isoforms
  - `0`: no filtering of mono-exonic isoforms, keep all monoexonic isoforms (default)
  - `1`: filtering of mono-exonic isoforms that are classified as intergenic, genic intron, genic genomic
  - `2`: filtering of all mono-exonic isoforms except those classified as FSM

**by specific genes**
- `export tgenesFile=<NA/tsv_file>`: keeping isoforms annotated to specific genes
  - `NA`: if not filtering by specific genes
  - `tsv_file`: path of tsv file listing gene names (i.e APP), no header

```
# filtering expression (keep all isoforms with minimum 2 reads across any 2 samples)
export nreads=2
export nsamples=2

# monoexonic filtering (iltering of mono-exonic isoforms that are classified as intergenic, genic intron, genic genomic)
monoexonic=1

# target genes for additional filtering (none)
tgenesFile=NA
```

## CPAT

Download the [pre-built CPAT hexamer tables and logit regression model](https://cpat.readthedocs.io/en/latest/#build-your-own-hexamer-table) from [here](https://sourceforge.net/projects/rna-cpat/files/prebuilt_models/) and specify the paths. 

> [!Important]
> Make sure to specify the hexamer table and model to the correct species of interest.

- `export HEXAMER`: path to downloaded pre-built hexamer table
- `export LOGITMODEL`: path to logit regression model

```
export HEXAMER=<vignette_downloaded_full_path>/References/CPAT/Human_Hexamer.tsv
export LOGITMODEL=<vignette_downloaded_full_path>/References/CPAT/Human_logitModel.RData
```