To run this pipeline, you will need to:

1. locate and ensure the [input basecalled sequencing data](#Input-basecalled-sequencing-data) is in fastq format
2. generate a [sample datasheet](#Sample-datasheet) (e.g. barcodes.csv) file documenting the samples and barcodes 
3. generate a [configuration file](#Configuration-file) (e.g. input.config) of the paths and parameters  
4. [Optional] generate a [manifest](#QC-manifest) (e.g. manifest_QC.csv) for running the QC report 

<br> 

## Input basecalled sequencing data

The data provided by the Exeter Sequencing Services is typically already basecalled using _Dorado_ and are in a FASTQ format, in a similar format to the below.

* `Batch`: Data from each flow cell (Batch1, Batch2, Batch3...Batch 5). If only one flow cell was used, there would be only one folder labelled Batch1. 
* `barcode01`: Data corresponding to the barcodes unique to the sample. There are 24 folders referring to the 24 barcodes (barcode01, barcode02, barcode03...barcode24). If multiplexing was not performed (i.e. only one sample per flow cell), there will be no barcodes folders.
* `fastq.gz`: Basecalled FASTQ file.

Specify the full path of the common parent directory of basecalled FASTQ files for each flow cell in the [configuration file](#Configuration-file). For example: 
```
export DEMULTIPLEX_DIR=(<full_path>/0_raw/)
```

>[!Important]
> The current pipeline is developed for basecalled FASTQ data as input. If your sequencing data is in Pod5 format (i.e. not been basecalled), please [basecall](https://github.com/nanoporetech/dorado) before proceeding! 

### Multiple samples, 1 or more flow cells 
Typical tree structure of basecalled data in a project where samples were multiplexed and multiple flow cells were used:
```
0_raw*
├── Batch1/  
│   ├── barcode01/
│   │   ├── PAY95343_pass_barcode01_*.fastq.gz
│   │   └── ...
│   └── barcode02/
│       ├── PAY95343_pass_barcode02_*.fastq.gz
│       └── ...
|   └── barcode03/
│   └── ...
|   └── barcode24/
├── Batch2/
│   ├── barcode01/
│   │   ├── PAY95343_pass_barcode01_*.fastq.gz
│   │   └── ...
│   └── ...
├── Batch3/
│   └── ...
├── Batch4/
│   └── ...
````

>[!Note]
> Each barcode folder (sample) has multiple FASTQ files, and more sequencing data for a sample results in more FASTQ files. You would notice that there will be a few FASTQ files even in the folders where the barcode has not be used - this files are ignored in the pipeline. 

### 1 sample per flow cell, 1 or more flow cells 
Typical tree structure of basecalled data in a project where only one sample was multiplexed but multiple flow cells were used (so no intermediate barcode folders):
```
0_raw*
├── Batch1/   # this might be labelled as some random strings: i.e. P0179_20250326_11623
|   ├── fastq_pass/
│   │   ├── PBC91115_pass_*.fastq.gz
│   │   └── ...
├── Batch2/   # this might be labelled as some random strings: i.e. P0179_20250326_11623
|   ├── fastq_pass/
│   │   ├── PBC91115_pass_*.fastq.gz
│   │   └── ...

````

>[!Tip]
> It is worth organising your input sequencing data in a similar folder structure to the above tree diagram in order to easily specify the file paths and 
avoid confusion in the sample datasheet.

<br> 

## Sample datasheet

This datasheet is essential for projects where multiple samples have been sequenced in either 1 or multiple flow cells, and as such multiple barcodes are used. As shown in the above tree diagrams, data is generated even for barcodes that may not have been used in the experiment. It is therefore imperative to only process sequencing data corresponding to the barcodes used. 

Please create this as a CSV file and save it to a location accessible on the Linux machine. 
Set `BARCODE_CONFIG` to the full path of the saved file in the [configuration file](#Configuration-file). 
```
BARCODE_CONFIG=${SCRIPT_ROOT}/config/barcode.csv
export ALL_SAMPLES_NAMES=($(awk -F "\"*,\"*" '{print $1}' ${BARCODE_CONFIG})) # no need to update
```

### Multiple samples, 1 or more flow cells 
The [CSV](https://github.com/SziKayLeung/LRPipeline/blob/dev_ont/ont_cDNA/config/barcode_mulipleFlowCells.csv) file needs to have three columns: 
1. 1st column lists the labelled flow cell and barcodes used, separated by an underscore. **The first part before the underscore must exactly match the names of the corresponding flow cell, and the second part after the underscore must exactly match the corresponding barcode folder.** Conceptually, the underscore represents the directory separator `/`, so `Batch1_barcode01` corresponds to the path `Batch1/barcode01`, as shown in the tree diagram above. 
2. 2nd column refers to the corresponding sample ID for that barcode, which is used for labelling downstream files. 
3. 3rd column refers to the labelled flow cell 

```
# In this project, two flow cells were used (labelled Batch), each with three barcodes. 
# batch_barcode,sampleID,batch
Batch1_barcode01,sample1,Batch1
Batch1_barcode02,sample2,Batch1
Batch1_barcode03,sample3,Batch1
Batch2_barcode01,sample4,Batch2
Batch2_barcode02,sample5,Batch2
Batch2_barcode03,sample6,Batch2
```

>[!Important]
> Only specify the barcodes that were used in the experiment in the sample datasheet and make sure that they match the barcode folder name. 

<br> 

## Configuration file
The configuration file is important for specifying the paths and parameters to run the pipeline. Please see [here](https://github.com/SziKayLeung/LRPipeline/wiki/Create-a-config-file) on how to create a config file. 


<br> 

## QC manifest 
This CSV file is only required if you would like to run a QC report of the data analysis. Please see [here](https://github.com/SziKayLeung/LRPipeline/blob/dev_ont/ont_cDNA/config/manifestQC.csv) for an example.  
