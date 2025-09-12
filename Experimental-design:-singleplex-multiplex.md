It is imperative to specify the variables for whether multiplexing or singleplexing was performed. 

1. [Scenarios](#Scenarios)
2. [Arguments in config file](#arguments-in-config-file)   
* Whole transcriptome sequencing: SinglePlex
   * [One sample on one flow cell](#one-sample-on-one-flow-cell)
   * [One sample per flow cell, but multiple flow cells sequenced for project](#one-sample-across-multiple-flow-cells)
* Whole transcriptome sequencing: Multiplex
   * [Multiple samples on one flow cell](#multiple-samples-on-one-flow-cell)
   * [Multiple samples across multiple flow cells](#multiple-samples-across-multiple-flow-cells)
* [Targeted sequencing: Multiplex](#targeted-sequencing)

***

## Scenarios

The sequencing data from a single flow cell can either be derived from
- one sample i.e not multiplexed, `MULTIPEXING=FALSE`
or
- multiple samples i.e. multiplexed, `MULTIPEXING=TRUE` 

<br>
<p align="center">
<img src="https://github.com/user-attachments/assets/42b53968-53d2-491d-bf68-f325af4c5103" width="950" height="550">
</p>

In the case where multiplexing is performed, the raw fastq files delivered may either be.
1. **basecalled and demultiplexed** during sequencing using the minKNOW: all raw fastq files are deposited in separate barcode folders (i.e. `barcode01`, `barcode02`).   
2. **basecalled but not demultiplexed** using the minKNOW: all raw fastq files are deposited in one folder named `fastq_pass`
See [here](https://github.com/SziKayLeung/LRPipeline/wiki/Prepare-your-input-files) for example of input files. 

While it is easier and quicker to perform demultiplexing with the minKNOW, there are cases where manual de-multiplexing is preferred as the official demultiplexing software used by minKNOW (_Pychopper_) fails to identify the reads:
* when performing targeted sequencing by enriching specific genes
* when using non-ONT barcode barcodes for sequencing.  

In this scenario, we use a more flexible tool (_Porechop_) that allows users to optimise settings and add additional barcode sequences. 

<br> 

## Arguments in config file 

In order to set the pipeline correctly, the following arguments should be included in the config file: 

### Singleplex: whole transcriptome sequencing

#### one sample on one flow cell 

```
export numBatches=1
export numSamples=1
export MULTIPLEXING=FALSE
export RAW_ROOT_DIR=(<full_path_basecalled_data>/fastq_pass) 
export MERGE_FASTQ=TRUE
```

#### one sample across multiple flow cells

```
# 1 sample per flow cell, and running total of 2 samples across 2 different flow cells
export numBatches=2
export numSamples=2

export MULTIPLEXING=FALSE
export RAW_ROOT_DIR=(
<full_path_basecalled_data_of_flow_cell_1>/fastq_pass 
<full_path_basecalled_data_of_flow_cell_2>/fastq_pass
) 
export MERGE_FASTQ=TRUE
```

### Multiplex (multiple samples) whole transcriptome sequencing

Variables assume demultiplex has already been performed and receiving basecalled files directly from MinKNOW (i.e. multiple FASTQ files per sample) and performing whole transcriptome sequencing. 

> [!Warning] 
> Always set `MULTIPLEXING=TRUE`. The `DEMULTIPLEX=TRUE/FALSE` is key whether to perform de-multiplexing (TRUE) or not (FALSE).

#### multiple samples on one flow cell 

```
# 7 samples on one flow cell
export numBatches=1
export numSamples=7

export MULTIPLEXING=TRUE
export DEMULTIPLEX=FALSE
export DEMULTIPLEX_DIR=(<parent_folder_to_all_flow_cells>) 
export DEMULTIPLEX_SOFTWARE=Pychopper
export SEQUENCING=whole
export MERGE_FASTQ=TRUE
```

#### multiple samples across multiple flow cells

```
# 7 samples per flow cell, total 14 samples on 2 flow cells
export numBatches=2
export numSamples=14

export MULTIPLEXING=TRUE
export DEMULTIPLEX=FALSE
export DEMULTIPLEX_DIR=(<parent_folder_to_all_flow_cells>) 
export DEMULTIPLEX_SOFTWARE=Pychopper
export SEQUENCING=whole
export MERGE_FASTQ=TRUE
```

> [!Important] 
> The variables are the same for multiple samples across one flow cell or multiple flow cells. The only difference is that the `DEMULTIPLEX_DIR` parent folder will contain either one or multiple subfolders, which will be specified in the [sample datasheet](https://github.com/SziKayLeung/LRPipeline/wiki/Prepare-your-input-files).

### Targeted sequencing

```
export MULTIPLEXING=TRUE
export DEMULTIPLEX=TRUE
export MERGE_FASTQ=TRUE
export DEMULTIPLEX_SOFTWARE=Porechop
export SEQUENCING=targeted
```
