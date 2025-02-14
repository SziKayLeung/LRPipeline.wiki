# Table of Contents
* [What are ERCCs?](#What-are-ERCC?)
* [How to analyse ERCCs in dataset?](#arguments-in-config-file)


## ERCC

ERCC spike-ins may be added into the experiment as part of QC and can be used to inform the data quality and accuracy of the bioinformatics pipeline. 

## ERCC analysis

>[!WARNING] 
> This analysis should only be performed after running the pipeline using the reference gtf and generating the main results.

We can analyse the ERCCs separately by copying the configuration file used for the main results and modifying it with the following adaptations:

```
export WKD_ROOT=/lustre/projects/Research_Project-MRC148213/lsl693/AD_Models/2_ONT_RNA/APPKI/ERCC/Batch1
export ERCC=TRUE
export GENOME_WKD_ROOT=/lustre/projects/Research_Project-MRC148213/lsl693/AD_Models/2_ONT_RNA/APPKI/Batch1

## Reference data filepaths
export GENOME_FASTA=/lustre/projects/Research_Project-MRC148213/lsl693/references/ERCC/ERCC92.fa
export GENOME_GTF=/lustre/projects/Research_Project-MRC148213/lsl693/references/ERCC/ERCC92.gtf
```
-  `export WKD_ROOT` to specify the directory for the ERCC dataset. 
>[!IMPORTANT] 
> This should be different to the directory with the main results

- `export ERCC=TRUE`: to create a symlink between the demultiplexed data that has been previously processed using the reference genome with this working directory
- `export GENOME_FASTA`: path to the ERCC reference fasta for alignment 
- `export GENOME_GTF`: path to the ERCC reference gtf for alignment 