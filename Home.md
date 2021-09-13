# What is ReMap ?
ReMap is a project which goal is to provide the largest catalogue of high-quality regulatory regions resulting from a large-scale integrative analysis of hundreds of transcription factors and general components of the transcriptional machinery from DNA-binding experiments. Check ReMap us here [http://remap.univ-amu.fr/](http://remap.univ-amu.fr/)

## What does this git contain ?

This git contain all files necessary to run analysis ReMap style from annotation files to the final bed catalogue. 

## Installation
Install the necessary environments in Conda or Docker.

## Git pull code
```
git pull git@github.com:remap-cisreg/remap-pipeline.git
```

## Conda install

You don't need to install specific Conda environments. 
Snakemake will create them from recipes in `2.scripts/conda_envirronment` during its first run.
Conda environments will be in the `.snakemake/conda` folder in the working directory.


## Docker images install

Docker images are found in the **Repository list** on [DockerHub](https://cloud.docker.com/u/benoitballester/repository/list)

Pull all necessary images
```
docker pull benoitballester/remap_bowtie2:latest
docker pull benoitballester/remap_aria2:latest
docker pull benoitballester/remap_phantompeakqualtools:latest
docker pull benoitballester/remap_trimgalore:latest
docker pull benoitballester/remap_bedtools:latest
docker pull benoitballester/remap_samtools:latest
docker pull benoitballester/remap_ucsc_apps:latest
``` 

## Singularity images install

If you use singularity, you will need to convert them into singularity images. 
Please refer to [Sylabs.io](https://singularity.lbl.gov/docs-docker)
```
```

## Project Structure 
ReMap pipeline is made of several workflows following each other.

### [Main Workflow: ReMap v4](https://github.com/remap-cisreg/remap-pipeline/wiki/Snakefile-ReMap-v4)
Main workflow with steps from downloading fastq to peakcalling.

### ReMap v4 with bigwig compute
This workflow is a spin-off Snakefile remap v4 doing bigwig files from fastq.

### [Post processing](https://github.com/remap-cisreg/remap-pipeline/wiki/Snakefile-Post-Processing)
Workflow creating the workflow catalog from peak calling. It does quality control.

### [Non redundant processing](https://github.com/remap-cisreg/remap-pipeline/wiki/Snakefile-Non-Redudant)
Workflow creating all and non redundant files peaks per TF and BIOTYPE  from ReMap catalog.

# Table of Contents
1. Installation

# Citation 
Manuscript in preparation. 