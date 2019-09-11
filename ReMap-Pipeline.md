# What is ReMap ?
ReMap is a project which goal is to provide the largest catalogue of high-quality regulatory regions resulting from a large-scale integrative analysis of hundreds of transcription factors and general components of the transcriptional machinery from DNA-binding experiments. 

# What does this git contain ?

This git contain all files necessary to run analysis ReMap style from annotation files to the final product !

## Project Structure 
ReMap pipeline is made of several workflows following each other.

### Snakefile remap v4
Main workflow with steps from downloading fastq to peakcalling.

[[https://github.com/remap-cisreg/remap-pipeline/blob/master/wiki/images/reulegraph.svg|alt=ReMap v4]]

#### Snakefile remap v4 bigwig 
This workflow is a spin-off Snakefile remap v4 doing bigwig file from fastq.

### Snakefile post proccessing(chip_exo)
Workflow creating the workflow catalog from peak calling. It does quality control.

### Snakefile non redundant
Workflow creating all and non redundant files peaks per TF and BIOTYPE  from ReMap catalog.

# Table of Contents
1. Installation