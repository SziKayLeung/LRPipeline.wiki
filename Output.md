An example of the intermediate folders and files generated after running the pipeline from start to finish is provided below.

* `0_log` = Logs from running the pipeline. 
* `1_demultiplex` = Raw basecalled data (fastq) from the sequencing services. The different batches refer to the different flow cells.   
* `1b_demultiplex_merged` = Fastq file for each sample.  
* `2_cutadapt_merge` = Fastq output for each sample from trimming adaptors using _Pychopper_/_Porechop_ and the orientated reads from running _Cutadapt_.
* `3_minimap` = [Minimap2](https://lh3.github.io/minimap2/minimap2.html) output bam and sam file after aligning each sample to reference genome.
* `4_tclean` = [Transcript Clean](https://github.com/mortazavilab/TranscriptClean?tab=readme-ov-file) fastq output from correcting reads in each sample.
* `5_align` =  [pbmm2](https://github.com/PacificBiosciences/pbmm2) fastq output after re-aligning corrected reads to reference genome.
* `6_collapse` = [isoseq3 collapse](https://isoseq.how/classification/isoseq-collapse.html) output
* `7_sqanti3` = [SQANTI3](https://github.com/ConesaLab/SQANTI3/tree/master)

Please refer to the above links for more information on the output files generated from the third-party software.    

<br>

```
Working_root_directory
├─ 0_log/
│  ├─ 2_cutadapt_minimap2_tclean-<jobsubmissionID>_0.e  # error files for sample 1 from running cutadatpt, minimap2, transcriptClean
│  ├─ 2_cutadapt_minimap2_tclean-<jobsubmissionID>_0.o  # output files for sample 1
│  ├─ 2_cutadapt_minimap2_tclean-<jobsubmissionID>_1.e  # error files for sample 2
│  ├─ 2_cutadapt_minimap2_tclean-<jobsubmissionID>_1.o  # output files for sample 2
│  ├─ 3_merged_collapse_sqanti3-<jobsubmissionID>.e     # error file from running collapse and sqanti across all samples
│  ├─ 3_merged_collapse_sqanti3-<jobsubmissionID>.o     # output file from running collapse and sqanti across all samples
├─ 1_demultiplex/
│  ├─ Batch1/
│  ├─ Batch2/
│  └─ ... (similar files for Batch1–Batch6)
│  └─ split/
├─ 1b_demultiplex_merged/
│  ├─ Batch1_barcode01_file_list.txt
│  ├─ Batch1_barcode01_merged.fastq
│  ├─ Batch1_barcode01_readstats.txt
│  ├─ Batch1_barcode02_file_list.txt
│  ├─ Batch1_barcode02_merged.fastq
│  ├─ Batch1_barcode02_readstats.txt
│  └─ ... (similar files for Batch1–Batch6)
├─ 2_cutadapt_merge/
│  ├─ Batch1_barcode01_merged_combined.fasta
│  ├─ Batch1_barcode01_merged_combined.fastq
│  ├─ Batch1_barcode01_merged_pychopperReport.pdf
│  ├─ Batch1_barcode01_pychopper.log
│  └─ ... (similar files for Batch1–Batch6)
├─ 3_minimap/
│  ├─ Batch1_barcode01_merged_combined.paf
│  ├─ Batch1_barcode01_merged_combined_filtered.sam
│  ├─ Batch1_barcode01_merged_combined_filtered_sorted.bam
│  ├─ Batch1_barcode01_merged_combined_filtered_sorted.bam.bai
│  ├─ Batch1_barcode01_merged_combined_filtered_sorted.bed12
│  ├─ Batch1_barcode01_merged_combined_mappedstats.txt
│  ├─ Batch1_barcode01_merged_combined_minimap2.log
│  └─ ... (similar files for Batch1–Batch6)
├─ 4_tclean/
│  ├─ Batch1_barcode01/
│  ├─ Batch1_barcode02/
│  └─ ... (all tclean batches)
├─ 5_cupcake/
│  ├─ 5_align/
│  ├─ 6_collapse/
│  ├─ 7_sqanti3/
````