
1. Git clone `LRPipeline` and `LOGen` repositories (see [Installation](https://github.com/SziKayLeung/LRPipeline/wiki/Installation-and-dependencies) page)

2. Create a barcode and sample file (see [here](https://github.com/SziKayLeung/LRPipeline/wiki/Barcode-&-sample-files) for instructions, [example of barcode](https://github.com/SziKayLeung/LRPipeline/blob/dev_ont/ont_cDNA/config/barcode.csv), and [example of sample file](https://github.com/SziKayLeung/LRPipeline/blob/dev_ont/ont_cDNA/config/sample_id.csv))

3. Create a config file specifying paths and parameters (see [here](https://github.com/SziKayLeung/LRPipeline/wiki/Create-a-config-file) for instructions and [example](https://github.com/SziKayLeung/LRPipeline/blob/dev_ont/ont_cDNA/config/config.yaml)). 
>[!Important]
>The variables defined in the config file will determine which tools are used for demultiplexing etc. See clarifications [here](https://github.com/SziKayLeung/LRPipeline/wiki/Experimental-design:-singleplex-multiplex) on how to set up a config file dependent on the experimental design (i.e. if multiplexing is performed, whole vs targeted sequencing)

4. On the ISCA command terminal, type the below:

```
source <path_to_config_file> 
```

5. Manually run the [pipeline.sh](https://github.com/SziKayLeung/LRPipeline/blob/dev_ont/ont_cDNA/run_pipeline.sh) on the ISCA command terminal (interactive node) from lines 26-64. 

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

    else

      sample=${ALL_SAMPLES_NAMES[0]}
      mkdir -p ${WKD_ROOT}/1_basecalled/original
      cp ${RAW_ROOT_DIR}/${sample}.fastq ${WKD_ROOT}/1_basecalled/original
      mv ${WKD_ROOT}/1_basecalled/original/${sample}.fastq ${WKD_ROOT}/1_basecalled/original/${sample}_merged.fastq
      cd ${WKD_ROOT}/1_basecalled
      seqtk split ${WKD_ROOT}/1_basecalled/original/${sample}_merged.fastq -n 20

      split -l $(( $(wc -l < ${WKD_ROOT}/1_basecalled/original/multiome_pilot_merged.fastq) / 20 / 4 * 4 )) \
        -d --additional-suffix=_merged.fastq ${WKD_ROOT}/1_basecalled/original/multiome_pilot_merged.fastq ${sample}_

    fi  
    ```

    </details>

6. Check that Step 5 ran successfully, by either checking that:
   * the original demultiplexed files are present in the `${WKD_ROOT}/1_demultiplex` **if** `MULTIPLEXING=TRUE` & `DEMULTIPLEX=FALSE`
   * there are files from performing Porechop in `${WKD_ROOT}/1_demultiplex/split` **if** `MULTIPLEXING=TRUE` & `SEQUENCING=TARGETED`
   * there are 20 files in `${WKD_ROOT}/1_basecalled` all ending `_merged.fastq` **if** `MULTIPLEXING=FALSE`

>[!Caution]
> Do not proceed if the checks in step 6 are not fulfilled!

7. Submit [job submission script](https://github.com/SziKayLeung/LRPipeline/blob/dev_ont/ont_cDNA/processing/2_cutadapt_minimap2_tclean.sh) for alignment and transcriptClean
   *  if MULTIPLEXING=TRUE 

      ```
      sbatch --array=0-$((numSamples - 1)) ${SCRIPT_ROOT}/processing/2_cutadapt_minimap2_tclean.sh <path_to_config_file>
      ```
   * if MULTIPLEXING=FALSE

     ```
     sbatch ${SCRIPT_ROOT}/processing/2_cutadapt_minimap2_tclean.sh <path_to_config_file> 
     ```

8. Once step 7 is complete, submit [job submission script](https://github.com/SziKayLeung/LRPipeline/blob/dev_ont/ont_cDNA/processing/3_merged_collapse_sqanti3.sh) for collapse and sqanti

    ```    
    sbatch ${SCRIPT_ROOT}/processing/3_merged_collapse_sqanti3.sh <path_to_config_file> 
    ```

> [!Important] 
> Only perform ERCC analysis if ERCC is included in the experiment and user wants to include output in QC, otherwise skip to step 10. 

9. Perform ERCC analysis (see [here](https://github.com/SziKayLeung/LRPipeline/wiki/ERCC) for instructions) by creating an ERCC config file (see [Example](https://github.com/SziKayLeung/LRPipeline/blob/dev_ont/ont_cDNA/config/config_ERCC.yaml)). 

   Then submit the job submission script (this should be completely very quickly):

   ```
   sbatch ${SCRIPT_ROOT}/processing/2_cutadapt_minimap2_tclean.sh <path_to_ERCC_config_file> 
   ```
   And then submit the following job submission script (this should also be performed very quickly)
   ```    
   sbatch ${SCRIPT_ROOT}/processing/3_merged_collapse_sqanti3.sh <path_to_ERCC_config_file> 
   ```

10. (Optional) Perform QC by creating a manifest file and submitting the job submission script:
   ```
   sbatch ${SCRIPT_ROOT}/processing/4_QC.sh <path_to_config_file> 
   ```

11. Perform [additional filtering of the transcriptome dataset and CPAT](https://github.com/SziKayLeung/LRPipeline/wiki/Additional-downstream-processing-post-SQANTI). 
   > [!Warning] 
   > Ensure the additional parameters and CPAT files are specified in the config file before running this script. Please check [here](https://github.com/SziKayLeung/LRPipeline/wiki/Create-a-config-file) for more information.

   ```
   sbatch ${SCRIPT_ROOT}/processing/5_post_sqanti.sh <path_to_config_file> 
   ```
