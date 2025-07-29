### Table of Contents
* [Pipeline](#Pipeline)
* [Rationale](#Rationale)
* [Assumptions and parameters](#assumptions-and-parameters)


***

### Pipeline
The long-read pipeline was developed to process long-read data from both Pacific Biosciences and Oxford Nanopore technologies using third-party packages and software. 

<p align="center">
<img src="https://github.com/user-attachments/assets/a407a3ac-a133-44cd-a5e4-988e66c7b1a7" width="400" height="500">
</p>

### Rationale

The rationale behind the choice of software was based on several factors, namely:
1. Validation of transcripts identified through this pipeline. 

2. The software's transparency, including a clear understanding of its outputs and functionality. For example, the `read_stat` file generated from the Iso-Seq collapse software clearly lists the reads that are collapsed into one transcript. 

3. The usage of spike-in controls to ensure to increase accuracy and precision of detecting true molecules, and removing artifacts. 

4. Ensure similar steps to process long-read data from both platforms for downstream merging, if required. 

### Assumptions and parameters

Listed below are the parameters that we have particularly specified when running the pipeline (these can be found in the `functions.sh` script), all other parameters were kept as default. 

* De-multiplexing using *Porechop* - the below parameters were taken from the Wellcome Trust Transcriptomics course 2018 led by I.Ragoussis's lab
```
porechop.py 
      --check_reads 1000 \
       # Reads with adapter sequences in the middle are likely chimeric or of low quality and should be discarded.
       # If Porechop detects an adapter in the middle of a read, it discards the entire read rather than attempting to trim or correct it.
      --discard_middle \
       # Adapters are expected to appear within the first or last 100 bases of the read.
       # Defines how much of the ends of the reads Porechop will search for adapter sequences. 
      --end_size 100 \
       # Adapter sequences shorter than 15 bases are not significant or cannot be confidently trimmed.
       # Sets the minimum length of an adapter sequence that Porechop will attempt to trim. This avoids over-trimming or false positives.
      --min_trim_size 15 \ 
       # Trimming an additional base beyond the detected adapter improves the quality of the trimmed read.
       # Ensures clean trimming by removing 1 additional base at the ends after the adapter is detected, to account for imprecise alignments.
      --extra_end_trim 1 \
       # At least 75% of bases in a read's end must match an adapter sequence for it to be considered an adapter.
       # Defines the stringency of adapter detection. This parameter assumes that high accuracy is necessary to avoid incorrect trimming.
      --end_threshold 75 \
      --verbosity 2
```

* For targeted data, we use a custom python script ([subset_polyA_polyT.py](https://github.com/SziKayLeung/LOGen/blob/master/assist_ont_processing/subset_polyA_polyT.py)) to subset reads that 
    * end with AAAAAAAAAA = plus reads 
    * start with TTTTTTTTTT = minus reads and therefore need to be reverse complemented 

  Reads that either do not end with a run of As or start with Ts as discarded as `NoPolyA_T`, and reads that have both A and Ts at the start and ends are 
  similarly discarded as `PolyAT`. Only the plus and reverse complemented minus reads are combined and taken forward for downstream analysis.
  A minimum of 10 As or 10 Ts are required for reads to be classified as either plus or minus reads.


*  `cutadapt -a "A{60}"`: only reads with polyA and polyT tails are kept, and polyA/T tails are longer than 60 nucleotides.

* `-ax splice` for alignment as recommended by *Minimap*. 

* `--maxLenIndel=10` for TranscriptClean (rather than the default `--maxLenIndel=5`)
This means that indels up to 10 bases in length will be considered for correction and any indels longer than 10 bases will be ignored or not corrected. We noticed that the default max length was too relaxed for nanopore sequencing as we observed many "jumps" across the reads:

<p align="center">
<img src="https://github.com/user-attachments/assets/bc934b5a-13ef-44e4-b218-f2731c829eae" width="500" height="200">
</p>

* `--min-aln-coverage 0.85 --min-aln-identity 0.95`: filter and collapse reads based on alignable length (>0.85) and identity (>0.95) (default: `--min-aln-coverage 0.99 --min-aln-identity 0.95`). 
The alignment coverage was lowered after analysis with ERCC spike-ins to achieve a balance between maximising coverage (especially for the less abundant molecules) and minimising false negatives from RNA degradation.

* `--do-not-collapse-extra-5exons`: 5' shorter transcripts which miss one or multiple 5' exons are not collapsed to a longer transcript.

* default parameters of Iso-Seq collapse
```
  --max-fuzzy-junction            INT    Ignore mismatches or indels shorter than or equal to N. [5]
  --max-5p-diff                   INT    Maximum allowed 5' difference if on same exon. [50]
  --max-3p-diff                   INT    Maximum allowed 3' difference if on same exon. [100]
```
<img width="786" height="267" alt="image" src="https://github.com/user-attachments/assets/64645222-af4f-4276-a935-09bbdd9302b3" />

Parameters suggested by Gloria Sheynkman's group:  
`--max-fuzzy-junction 0 --max-5p-diff 100 --max-3p-diff 200`
