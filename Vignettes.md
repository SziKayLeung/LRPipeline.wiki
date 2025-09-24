Please find below some vignettes to test-run this pipeline. 

### Vignette datasets
Each set of analysis contains an input folder with the files (basecalled FASTQ, samplesheet and config file) required to successfully run the data on ISCA, and an output folder with the expected output files if pipeline ran successfully. 

 
- [1 sample, 1 flow cell](https://sme.uds.exeter.ac.uk/folders/1828423803547d764b8f841f48cc52de) 
- [1 sample, multiple flow cells](https://sme.uds.exeter.ac.uk/folders/011e42e54613630fc962436944a606be) 
- [multiple sample, 1 flow cell](https://sme.uds.exeter.ac.uk/folders/ecac64e0675e5d1ebef78171b78ffe72)
- [multiple sample, multiple flow cells](https://sme.uds.exeter.ac.uk/folders/e0bf7e832c7d8077af3304ee4533764b)

### How to run vignettes
To run the vignettes:
1. Download respective datasets/analyses onto ISCA using the links above
2. Download the [references](https://sme.uds.exeter.ac.uk/folders/8be265d4ebe2b278b684169e0f11ef45) for the datasets  
3. Change the config file within the input folder with the corresponding paths 
4. Copy the below commands to run the individual vignette  

```
SCRIPT_ROOT=<full_directory_path>/LRPipeline/ont_cDNA
Whole_Transcriptome_Vignette=<full_directory_path>

# run 1 sample 1 flow cell 
sbatch ${SCRIPT_ROOT}/run_pipeline.sh ${Whole_Transcriptome_Vignette}/1_sample_1_flowcell/vignette_1_sample_1_flowcell_config.yaml

# run 1 sample multiple flowcell
sbatch ${SCRIPT_ROOT}/run_pipeline.sh ${Whole_Transcriptome_Vignette}/1_sample_multiple_flowcell/vignette_1_sample_multiple_flowcell_config.yaml

# run multiple sample across multiple flowcells
sbatch ${SCRIPT_ROOT}/run_pipeline.sh ${Whole_Transcriptome_Vignette}/multiple_sample_1_flowcell/vignette_multiple_sample_1_flowcell_config.yaml

# run multiple samples across multiple flowcells
sbatch ${SCRIPT_ROOT}/run_pipeline.sh ${Whole_Transcriptome_Vignette}/multiple_sample_multiple_flowcell/vignette_multiple_sample_multiple_flowcell_config.yaml
```

Please contact Darren Soanes (d.m.soanes@exeter.ac.uk) or Rosie Bamford (r.bamford@exeter.ac.uk) for any issues downloading the data.