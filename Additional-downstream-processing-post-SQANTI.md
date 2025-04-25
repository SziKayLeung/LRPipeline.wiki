# Table of Contents
* [Additional filtering of the transcriptome dataset](#Additional-filtering-of-the-transcriptome-dataset)
* [CPAT](#CPAT)

## Additional filtering of the transcriptome dataset 

While the pipeline is developed to remove technical artefacts (minimum alignment threshold, removing PCR artefacts during library preparation in SQANTI filter, see more under [Assumptions](https://github.com/SziKayLeung/LRPipeline/wiki/How-does-the-pipeline-work%3F)), additional filtering may be required. 

This may be in the form of:
* expression - retaining isoforms that are observed with a minimum number of reads across a minimum number of samples
* mono-exonic isoforms - retaining only multi-exonic isoforms and FSM mono-exonic isoforms, while removing all other mono-exonic isoform types
* specific genes - this is particularly essential if targeted sequencing was done 

These additional filters/parameters can be added into the [config](https://github.com/SziKayLeung/LRPipeline/wiki/Create-a-config-file) and by running this [script](https://github.com/SziKayLeung/LRPipeline/blob/dev_ont/ont_cDNA/processing/5_post_sqanti.sh) post SQANTI. 
The files with the following suffix post filtering would be generated:
* `_counts_filtered.gtf`
* `_counts_filtered.fa`

## CPAT 

We use CPAT to determine the RNA's coding probability and protein-coding potential. To achieve this goal, CPAT calculates scores of these 4 linguistic features from a set of known protein-coding genes and another set of non-coding genes.
* ORF size
* ORF coverage

* [Fickett TESTCODE](http://nar.oxfordjournals.org/content/10/17/5303.abstract)

* [Hexamer usage bias](http://nar.oxfordjournals.org/content/20/24/6441.abstract)  

Ensure to download the [pre-built CPAT hexamer tables and logit regression model](https://cpat.readthedocs.io/en/latest/#build-your-own-hexamer-table) from [here](https://sourceforge.net/projects/rna-cpat/files/prebuilt_models/) and specify the paths in the [config](https://github.com/SziKayLeung/LRPipeline/wiki/Create-a-config-file). CPAT will run as part of this pipeline in this [script](https://github.com/SziKayLeung/LRPipeline/blob/dev_ont/ont_cDNA/processing/5_post_sqanti.sh) post filtering, using the fasta file generated from `_counts_filtered.fa` as input. Of note, if no

Finally, CPAT generates an `output.ORF_prob.tsv` which lists all the possible ORFs and we have developed a script to only extract the fasta file of the best ORF (determined by probability).