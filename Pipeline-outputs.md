# Introduction

There are different parts of the pipeline, and thus we've broken this page down into the different sections. Importantly, this wiki will also contain information on what the columns are/format is in files that are frequently used.

# Pipeline output 

## Index (`configs/index.config`)

1. `output/input/index-params.json`: JSON file giving all the parameters passed to the pipeline (useful for trying to reproduce someone else's results).
2. `output/logging/pipeline-version.txt`: Version of the pipeline with which index directory was created.
3. `output/logging/time.txt`: Start time of index workflow run.
4. `output/logging/trace.txt`: Nextflow trace file containing logging information for each process performed during the workflow run.
5. `output/results/core_nt`: Directory containing extracted BLAST database files for BLASTing against core_nt.
6. `output/results/bt2-virus-index`: Directory containing Bowtie2 index for host-infecting viral genomes.
7. `output/results/bt2-human-index`: Directory containing Bowtie2 index for the human genome.
8. `output/results/bt2-other-index`: Directory containing Bowtie2 index for other contaminant sequences.
9. `output/results/bbm-human-index`: Directory containing BBMap index for the human genome.
10. `output/results/bbm-other-index`: Directory containing BBMap index for other contaminant sequences.
11. `output/results/kraken_db`: Directory containing Kraken2 reference database (by default, the most recent version of Standard).
12. `output/results/virus-genomes-filtered.fasta.gz`: FASTA file containg host-infecting viral genomes downloaded from viral Genbank (filtered to remove transgenic, contaminated, or erroneous sequences).
13. `virus-genome-metadata-gid.tsv.gz`: Genome metadata file generated during download of HV genomes from viral Genbank, annotated additionally with Genome IDs used by Bowtie2 (allowing mapping between genome ID and taxid).
14. `output/results/ribo-ref-concat.fasta.gz`: Reference database of ribosomal LSU and SSU sequences from SILVA.
15. `output/results/taxonomy-nodes.dmp`: Taxonomy dump file from NCBI mapping between taxids and their parents in the NCBI taxonomy tree structure.
16. `output/results/taxonomy-names.dmp`: Taxonomy dump file from NCBI mapping between taxids and taxon names.
17. `output/results/total-virus-db-annotated.tsv.gz`: Database generated from NCBI taxonomy and Virus-Host-DB giving taxonomy and host-infection information for each viral taxon.

## Run (`configs/run.config`)

1. `output/input`: Directory containing saved input information (useful for trying to reproduce someone else's results)
    1. `adapters.fasta`: FASTA file of adapter sequences used for adapter screening.
    2. `run-params.json`: JSON file giving all the parameters passed to the pipeline.
    3. `index-params.json`: JSON file giving parameters used to generate index directory (`params.ref_dir`).
    4. `samplesheet.csv`: Copy of the samplesheet file used to configure the pipeline (specified by `params.sample_sheet`).
2. `output/logging`: Log files containing meta-level information about the pipeline run itself.
    1. `pipeline-version.txt`: Version of the pipeline used for the run.
    2. `time.txt`: Start time of the run.
    3. `trace.txt`: Tab delimited log of all the information for each task run in the pipeline including runtime, memory usage, exit status, etc. Can be used to create an execution timeline using the the script `bin/plot-timeline-script.R` after the pipeline has finished running. More information regarding the trace file format can be found [here](https://www.nextflow.io/docs/latest/reports.html#trace-file).
    4. `pipeline-version-index.txt`: Version of pipeline used to generate index directory (`params.ref_dir`).
3. `output/intermediates`: Intermediate files produced by key stages in the run workflow, saved for nonstandard downstream analysis.
    1. `reads/cleaned`: Directory containing paired FASTQ files for cleaned reads (i.e. the output of the preprocessing phase described above).
    2. `reads/raw_viral`: Directory containing raw reads corresponding to those reads that survive initial viral screening with BBDuk.
4. `output/results`: Directory containing processed results files for standard downstream analysis.
    1. `qc_basic_stats.tsv.gz`: Summary statistics for each sample at each stage of the preprocessing phase (`stage`), including:
        - GC content (`percent GC`);
        - Average read length (`mean_seq_len`);
        - Number of read pairs (`n_read pairs`);
        - Approximate number of base pairs in reads (`n_bases_approx`);
        - Percent duplicates as measured by FASTQC (`percent_duplicates`);
        - Pass/fail scores for each test conducted by FASTQC.
    2. `qc_adapter_stats.tsv.gz`: Adapter statistics calculated by FASTQC for each sample and preprocessing stage, given as a percentage of reads containing adapter content (`pc_adapters`) at each position along the read (`position`) for each adapter detected (`adapter`) for each read in the read pair (`read_pair`).
    3. `qc_quality_base_stats.tsv.gz`: Per-base read-quality statistics calculated by FASTQC for each sample and preprocessing stage, given as the mean Phred score (`mean_phred_score`) at each position along the read (`position`) for each read in the read pair (`read_pair`).
    4. `qc_quality_sequence_stats.tsv.gz`: Per-sequence read-quality statistics calculated by FASTQC for each sample and preprocessing stage, given as the number of reads (`n_sequences`) with a given mean Phred score (`mean_phred_score`) for each read in the read pair (`read_pair`).
    5. `virus_hits_db.tsv.gz`: TSV output by the viral identification phase, giving information about each read pair assigned to a host-infecting virus.
    6. `virus_clade_counts.tsv.gz`: Summary of the previous file giving the number of HV read pairs mapped to each viral taxon. Includes both read pairs mapped directly to that taxon (`n_reads_direct`) and to that taxon plus all descendent taxa (`n_reads_clade`).
    3. `blast_hits_paired.tsv.gz`: Summarized BLASTN output for putative HV read pairs, giving, for each read pair and subject taxid:
        - The number of reads in the read pair with high-scoring matches to that taxid (`n_reads`).
        - The best bitscores of alignments to that taxid for each matching read (`bitscore_max` and `bitscore_min`)[^bitscore].
    8. `kraken_reports_merged.tsv.gz`: Kraken output reports in TSV format, labeled by sample and ribosomal status.
    9. `bracken_reports_merged.tsv.gz`: Bracken output reports in TSV format, labeled by sample and ribosomal status.

[^bitscore]: If only one read aligns to the target, these two fields will be identical. If not, they will give the higher and lower of the best bitscores for the two reads in the pair..

## Validation (`configs/run_validation.config`)

3. `blast_hits_paired.tsv.gz`: Summarized BLASTN output for putative HV read pairs, giving, for each read pair and subject taxid:
        - The number of reads in the read pair with high-scoring matches to that taxid (`n_reads`).
        - The best bitscores of alignments to that taxid for each matching read (`bitscore_max` and `bitscore_min`)[^bitscore].

# Detailed run output

Given that most people are going to most often deal with the run output, we've decided it would be helpful to label what the different columns are for some of the key files. 