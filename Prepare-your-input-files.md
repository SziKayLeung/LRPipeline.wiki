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

Make note of the full path of the common parent directory of basecalled FASTQ files for each flow cell, as they will be needed in the [configuration file](#Configuration-file). 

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

This datasheet is essential to document which samples have been processed. It is particularly important in projects where multiple samples have been sequenced in either 1 or multiple flow cells, and as such multiple barcodes are used. As shown in the above tree diagrams, data is generated even for barcodes that may not have been used in the experiment. It is therefore imperative to only process sequencing data corresponding to the barcodes used. 

Create an `inputs` folder within your project and save the csv there:
```
cd <Path to project directory>
mkdir inputs
```

Once the file is saved there, `ls inputs` should return `samplesheet.csv` (as well as anything else in the file).

### 1 sample per flow cell 
The [sample datasheet](https://github.com/SziKayLeung/LRPipeline/blob/dev_ont/ont_cDNA/input/samplesheet/1_sample_multiple_flowcell_samplesheet.csv) is used to specify the names of the samples sequenced in each flow cell with each row corresponding to one sample. The names will be used as prefix for all downstream output files, including the abundance column in the SQANTI output classification file. 

```
# In this project, two samples were sequenced across two flow cells (1 sample per flow cell)
mouse_pilot
mouse_pilot2
```

### Multiple samples in 1 or more flow cells 
The csv [sample datasheet](https://github.com/SziKayLeung/LRPipeline/blob/dev_ont/ont_cDNA/input/samplesheet/multiple_sample_multiple_flowcell_samplesheet.csv) file is important to specify which samples to process, and needs to have three columns: 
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
