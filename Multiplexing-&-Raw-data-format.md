## Table of Contents
* [Scenarios](#Scenarios)
* [Arguments in config file](#arguments-in-config-file)
   * [Demultiplexed using minKNOW](#demultiplexed-using-minKNOW)
   * [Not demultiplexed using minKNOW: Whole Transcriptome dataset](#not-demultiplexed-using-minknow-whole-transcriptome-dataset)
   * [Not demultiplexed using minKNOW: Targeted dataset](#not-demultiplexed-using-minknow-targeted-dataset)

## Scenarios
Depending on the when the sequencing was generated, the raw fastq files delivered may either be:
1. **basecalled and demultiplexed** during sequencing using the minKNOW: all raw fastq files are deposited in separate barcode folders (i.e. `barcode01`, `barcode02`).   
2. **basecalled but not demultiplexed** using the minKNOW: all raw fastq files are deposited in one folder named `fastq_pass`

While it is easier and quicker to perform demultiplexing with the minKNOW, there are cases where manual de-multiplexing is preferred as the official demultiplexing software used by minKNOW (_Pychopper_) fails to identify the reads:
* when performing targeted sequencing by enriching specific genes
* when using non-ONT barcode barcodes for sequencing.  

In this scenario, we use a more flexible tool (_Porechop_) that allows users to optimise settings and add additional barcode sequences. 

<br>
<p align="center">
<img src="https://github.com/user-attachments/assets/6949b039-485d-4882-a1dd-eeaeb4005282" width="750" height="400">
</p>

## Arguments in config file 
In order to set the pipeline correctly, the following arguments should be included in the config file: 
> [!Note] 
> Although we always set `MULTIPLEXING=TRUE`, this is not necessary for the config file. Rather the `DEMULTIPLEX=TRUE/FALSE` is key whether to perform de-multiplexing (TRUE) or not (FALSE)


### Demultiplexed using minKNOW
```
export MULTIPLEXING=TRUE
export DEMULTIPLEX=FALSE
export DEMULTIPLEX_DIR=<path_to_folder_with_barcodes>
export MERGE_FASTQ=TRUE
export DEMULTIPLEX_SOFTWARE=Pychopper
export SEQUENCING=whole
```
> [!Important] 
> Define the path to the folder with the files already demultiplexed into the corresponding barcodes, otherwise the script will not run correctly.

### Not demultiplexed using minKNOW: Whole Transcriptome dataset
```
export MULTIPLEXING=TRUE
export DEMULTIPLEX=TRUE
export MERGE_FASTQ=TRUE
export DEMULTIPLEX_SOFTWARE=Pychopper
export SEQUENCING=whole
```

### Not demultiplexed using minKNOW: Targeted dataset
```
export MULTIPLEXING=TRUE
export DEMULTIPLEX=TRUE
export MERGE_FASTQ=TRUE
export DEMULTIPLEX_SOFTWARE=Porechop
export SEQUENCING=targeted
```
> [!Warning] 
> The difference between this combination and the others is setting `DEMULTIPLEX_SOFTWARE=Porechop` and `SEQUENCING=targeted`.
