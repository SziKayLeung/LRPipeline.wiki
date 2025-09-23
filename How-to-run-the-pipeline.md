Once you have installed the needed dependencies (see [Installation](https://github.com/SziKayLeung/LRPipeline/wiki/Installation-and-dependencies)) and created the needed files (see [Prepare your input files](https://github.com/SziKayLeung/LRPipeline/wiki/Prepare-your-input-files) and [Create a config file](https://github.com/SziKayLeung/LRPipeline/wiki/Create-a-config-file)), you can start running the pipeline by doing the following


1. On the ISCA command terminal, source the config to load in your settings:

```
source <path_to_config_file> 
```

2. Copy the below code to the terminal to create the output folders:
```
if [ ${DEMULTIPLEX} == TRUE ]; then
  mkdir -p ${WKD_ROOT}/1_basecalled
else
  mkdir -p ${WKD_ROOT}/1_demultiplex ${WKD_ROOT}/1b_demultiplex_merged
fi
mkdir -p ${WKD_ROOT}/0_log
mkdir -p ${WKD_ROOT}/2_cutadapt_merge ${WKD_ROOT}/3_minimap ${WKD_ROOT}/4_tclean ${WKD_ROOT}/5_cupcake
mkdir -p ${WKD_ROOT}/5_cupcake/5_align
mkdir -p $WKD_ROOT/5_cupcake/5_align/combined
mkdir -p $WKD_ROOT/5_cupcake/6_collapse $WKD_ROOT/5_cupcake/7_sqanti3
```

3. If `MULTIPLEXING=TRUE`: Manually run the [pipeline.sh](https://github.com/SziKayLeung/LRPipeline/blob/dev_ont/ont_cDNA/run_pipeline.sh) on the ISCA command terminal (interactive node) from lines 26-64. Otherwise skip to Step 4.

    <details>
    <summary>Click to copy the specific code</summary>

    ```bash
    if [ "${MULTIPLEXING}" == TRUE ]; then 

      if [ "${DEMULTIPLEX}" == "TRUE" ]; then 

        if [ "${SEQUENCING}" == "targeted" ]; then

          ls ${raw_merged_fastq_files}/*fastq* > ${WKD_ROOT}/1_demultiplex/split/all_fastq.txt
          split -n l/20 -d --additional-suffix=.txt ${WKD_ROOT}/1_demultiplex/split/all_fastq.txt ${WKD_ROOT}/1_demultiplex/split/splitfastq_
          echo "Performed targeted sequencing or use of custom barcodes: using Porechop for demultiplexing primers and barcodes"
          jobid1=$(sbatch ${SCRIPT_ROOT}/processing/1_demux_porechop.sh ${config} | awk '{print $NF}')

        else
          echo "Performed whole transcriptome sequencing or use of standard barcodes: using Pychopper for demultiplexing primers and barcodes"
          jobid1=$(sbatch ${SCRIPT_ROOT}/processing/1_demux_pychopper.sh)

        fi

      else

        # create a symlink between $WKD_ROOT/1_demultiplex and already demuxed folder (overwrites)
        ln -sf ${DEMULTIPLEX_DIR}/* "${WKD_ROOT}/1_demultiplex"
        echo "Demultiplexing already performed"

      fi
    
    fi
    ```

    </details>

4. If `MULTIPLEXING=TRUE`, check that Step 3 ran successfully, by either checking that:
   * the original demultiplexed files are present in the `${WKD_ROOT}/1_demultiplex` **if** `MULTIPLEXING=TRUE` & `DEMULTIPLEX=FALSE`
   * there are files from performing Porechop in `${WKD_ROOT}/1_demultiplex/split` **if** `MULTIPLEXING=TRUE` & `SEQUENCING=TARGETED`

>[!Caution]
> Do not proceed if the checks in step 4 are not fulfilled!

5. Submit [job submission script](https://github.com/SziKayLeung/LRPipeline/blob/dev_ont/ont_cDNA/processing/2_cutadapt_minimap2_tclean.sh) for alignment and transcriptClean
   *  if `MULTIPLEXING=TRUE`

      ```
      sbatch --array=0-$((numSamples - 1)) ${SCRIPT_ROOT}/processing/2_cutadapt_minimap2_tclean.sh <path_to_config_file>
      ```
   * if `MULTIPLEXING=FALSE`

     ```
     totalSplitSamples=$((numSamples * 20))
     sbatch --array=0-$((totalSplitSamples - 1))%5 ${SCRIPT_ROOT}/processing/2_cutadapt_minimap2_tclean.sh <path_to_config_file> 
     ```

6. Once step 5 is complete, submit [job submission script](https://github.com/SziKayLeung/LRPipeline/blob/dev_ont/ont_cDNA/processing/3_merged_collapse_sqanti3.sh) for collapse and sqanti

    ```    
    sbatch ${SCRIPT_ROOT}/processing/3_merged_collapse_sqanti3.sh <path_to_config_file> 
    ```

> [!Important] 
> Only perform ERCC analysis if ERCC is included in the experiment and user wants to include output in QC, otherwise skip to step 8. 

7. Perform ERCC analysis (see [here](https://github.com/SziKayLeung/LRPipeline/wiki/ERCC) for instructions) by creating an ERCC config file (see [Example](https://github.com/SziKayLeung/LRPipeline/blob/dev_ont/ont_cDNA/config/config_ERCC.yaml)). 

   Then submit the job submission script (this should be completely very quickly):

   ```
   sbatch ${SCRIPT_ROOT}/processing/2_cutadapt_minimap2_tclean.sh <path_to_ERCC_config_file> 
   ```
   And then submit the following job submission script (this should also be performed very quickly)
   ```    
   sbatch ${SCRIPT_ROOT}/processing/3_merged_collapse_sqanti3.sh <path_to_ERCC_config_file> 
   ```

8. (Optional) Perform QC by creating a manifest file and submitting the job submission script:
   ```
   sbatch ${SCRIPT_ROOT}/processing/4_QC.sh <path_to_config_file> 
   ```

9. Perform [additional filtering of the transcriptome dataset and CPAT](https://github.com/SziKayLeung/LRPipeline/wiki/Additional-downstream-processing-post-SQANTI). 

> [!Warning] 
> Ensure the additional parameters and CPAT files are specified in the config file before running this script. Please check [here](https://github.com/SziKayLeung/LRPipeline/wiki/Create-a-config-file) for more information.

   ```
   sbatch ${SCRIPT_ROOT}/processing/5_post_sqanti.sh <path_to_config_file> 
   ```
