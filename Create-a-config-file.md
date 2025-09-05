To run the bioinformatics pipeline, a config file of the file paths and parameters are required:
* [Root directories](#Root-Directories)
* [Input](#Input)
* [Multiplexing](#Multiplexing)
* [References](#References)
* [Software](#Software)
* [Parameters](#Parameters)

Optional parameters for post _SQANTI_ analysis
* [Additional filtering](#Additional-filtering)
* [CPAT](#CPAT)


***

## Root Directories

- `export SCRIPT_ROOT`: path to the LRPipeline GitHub repository scripts (see [here](https://github.com/SziKayLeung/LRPipeline/wiki/Installation-and-dependencies) for more information) 
- `export WKD_ROOT`: path to the root directory for output files generated from this pipeline
- `export META_ROOT`: path to the directory where the sample datasheet is uploaded (see [here](https://github.com/SziKayLeung/LRPipeline/wiki/input) for more information) 
- `export LOGEN_ROOT`: path to the LOGen GitHub repository scripts (see [here](https://github.com/SziKayLeung/LRPipeline/wiki/Installation-and-dependencies) for more information) 

>[!Warning]
> Ensure the WKD_ROOT path exists! 

```
export SCRIPT_ROOT=/lustre/projects/Research_Project-MRC148213/lsl693/scripts/LRPipeline/ont_cDNA
export WKD_ROOT=/lustre/projects/Research_Project-MRC148213/lsl693/AD_BDR/D_ONT
export META_ROOT=/lustre/projects/Research_Project-MRC148213/lsl693/AD_BDR/0_metadata/B_ONT
export LOGEN_ROOT=/lustre/projects/Research_Project-MRC148213/lsl693/scripts/LOGen
```

<br>
 
## Input

- `export NAME`: output project name 
- `export numBatches`: number of flow cells used
- `export numSamples`: number of samples sequenced across all flow cells 

```
export NAME=APPKIB1 
export numBatches=6
export numSamples=42
```

## Multiplexing

-  `export MULTIPEXING=<TRUE><FALSE>` to specify whether multiplexing was performed
    - `TRUE` if more than one sample was sequenced on one flow cell
    - `FALSE` if only one sample sequenced on one flow cell 

-  `export DEMULTIPEX=<TRUE><FALSE>` to specify whether de-multiplexing is required [Default = FALSE]

-  `export DEMULTIPLEX_DIR`: paths of the common parent directory of basecalled FASTQ files for each flow cell if `DEMULTIPLEX=TRUE`. The subfolders (e.g., Batch1, Batch2) should be placed inside this common parent directory. Please see [here](https://github.com/SziKayLeung/LRPipeline/wiki/input) for more information.

-  `export RAW_ROOT_DIR`: path of basecalled FASTQ files for each flow cell if `DEMULTIPLEX=FALSE`

- `export SEQUENCING=<targeted><whole>` to specify which tool to use for de-multiplexing if `DEMULTIPEX=TRUE`
  - `targeted`: a panel genes were enriched for sequencing, run *porechop*
  - `whole`: whole transcriptome profiling, run *pychopper*  

- `export DEMULTIPLEX_SOFTWARE=<Porechop><Pychopper>`

- `export MERGE_FASTQ=<TRUE><FALSE>` to specify whether to merge the fastq files in the demultiplexed folders
  - `TRUE`: generates `/1b_demultiplex_merged/<sample>_merged.fasta`

- `export BARCODE_CONFIG`: path of the uploaded sample datasheet. Please see [here](https://github.com/SziKayLeung/LRPipeline/wiki/input) for more information. 

Below is the typical configuration for a project where whole transcriptome sequencing was performed with where multiple samples were sequenced across multiple flow cells, and the demultiplexing has already been performed.  

```
export SEQUENCING=whole
export MULTIPLEXING=TRUE
export DEMULTIPLEX=FALSE
export DEMULTIPLEX_DIR=(/lustre/projects/Research_Project-MRC190311/longReadSeq/ONTRNA/Mouse/APPKI/0_raw/)
export MERGE_FASTQ=TRUE
export DEMULTIPLEX_SOFTWARE=Pychopper
BARCODE_CONFIG=${SCRIPT_ROOT}/config/barcode.csv
export ALL_SAMPLES_NAMES=($(awk -F "\"*,\"*" '{print $1}' ${BARCODE_CONFIG})) # no need to update
```

For more details on setting the correct combinations and which arguments are required, please see [Experimental-design:-singleplex-multiplex](https://github.com/SziKayLeung/LRPipeline/wiki/Experimental-design:-singleplex-multiplex).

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


<br>

```
## Reference data filepaths
export GENOME_FASTA=/lustre/projects/Research_Project-MRC148213/lsl693/references/human/hg38.fa
export GENOME_GTF=/lustre/projects/Research_Project-MRC148213/lsl693/references/annotation/gencode.v48.annotation.gtf
```


<br>

## Software 

Path to other third-party tools 

<br>

```
# Path to software root directory
export SOFTDIR=/lustre/projects/Research_Project-MRC148213/lsl693/software

# Porechop
export PORECHOP=${SOFTDIR}/Porechop/porechop-runner.py

# TranscriptClean
export TCLEAN=${SOFTDIR}/TranscriptClean/TranscriptClean.py

# SQANTI
export SQANTI3_DIR=${SOFTDIR}/SQANTI3
export SQANTI_JSON=/lustre/projects/Research_Project-MRC190311/scripts/sequencing/longReadseq/SQANTI3-5.1/SQANTI3-5.1/utilities/filter/filter_adapted.json
CAGE_PEAK=$SQANTI3_DIR/data/ref_TSS_annotation/human.refTSS_v3.1.hg38.bed
POLYA=$SQANTI3_DIR/data/polyA_motifs/mouse_and_human.polyA_motif.txt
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
export HEXAMER=/lustre/projects/Research_Project-MRC148213/lsl693/references/CPAT/Human_Hexamer.tsv
export LOGITMODEL=/lustre/projects/Research_Project-MRC148213/lsl693/references/CPAT/Human_logitModel.RData
```