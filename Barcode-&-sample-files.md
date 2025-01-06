Aside from the [config](https://github.com/SziKayLeung/LRPipeline/wiki/Create-a-config-file) file, the user will also need to create the following files:

1. `barcode.csv` (see [example](https://github.com/SziKayLeung/LRPipeline/blob/dev_ont/ont_cDNA/config/barcode.csv))  
This file is needed post-demultiplexing to process the individual samples and consists of two columns: <barcode> <sample>. The first column is used for downstream naming of files. 

> [!NOTE]
> Specify the path of the barcode file in the config: `BARCODE_CONFIG=${SCRIPT_ROOT}/config/barcode.csv`

> [!CAUTION]
>If demultiplexing has already been performed on the machine with generation of multiple folders (e.g., barcode01, barcode02, etc.) of the respective barcodes and demultiplexing is therefore not needed (i.e. `export DEMULTIPLEX = FALSE`), **the names of these folders must be listed in the first column** of the barcode.csv file. Otherwise, the script will fail to recognise the samples.

2. `sample_id.csv` (see [example](https://github.com/SziKayLeung/LRPipeline/blob/READMEs/ont_cDNA/config/sample_id.csv))  
This file is needed to replace the "barcode" prefixes with more recognisable IDs after alignment. It also consists of two columns: <old_name> <new_name>. This sample names in the first column (old_name) should match the sample names in the first column of the `barcode.csv`. 

> [!CAUTION]
> When adding the old name and new name, ensure to add `_mapped` to the end of the sample names (i.e. old name = barcode01_mapped, new name = MouseSample1_mapped)

3. `manifest_QC.csv`
This file is needed for defining the descriptions in the QC report, and consists of the following columns:
* sample 
* cellType: <NA> if not cell-specific
* individual
* phenotype
* sex
* ID: relates to the filename
* tissue
* batch
* species
