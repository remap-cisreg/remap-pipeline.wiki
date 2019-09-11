# Description
Main workflow with steps from downloading fastq to peakcalling.

# Quick Usage
A more in depth explanation is (here)[# Usage]

## Rulegraph
[[https://github.com/remap-cisreg/remap-pipeline/blob/master/wiki/images/rulegraph.svg|alt=rulegraph]]

# Usage

## Requirements

### Software
If you have Conda, all environment recipes we used for ReMap 2020 are in 2.scripts/conda_envirronment in YAML format.
Docker/Singularity images are not in this because of space issues.

If you don't want to want to use Conda or want to create your own images here are the required tools and versions:
* Aria2 >= 1.34.0
* Trim Galore >= 0.4.3
* Bowtie2 >= 2.3.4.1
* Samtools >= 1.9
* Macs2 >= 2.1.1.20160309

### Config files
Config files are in JSON format only. They can be anywhere, but we recommend that you put them in 2.scripts/cluster_configuration or 2.scripts/snakemake_configuration for organisation. They are files specific to Snakemake workflow.

#### Cluster config
JSON files containing information needed to run the workflow on cluster architecture (for more information  https://snakemake.readthedocs.io/en/stable/snakefiles/configuration.html?highlight=cluster#cluster-configuration). 
If you want to quickly run the workflow, just modify one example already in 2.scripts/cluster_configuration.

Minimum information are in the __default__ are:
* "queue": name of the queue.
* "node": number of node used by each rules.
* "thread": number of cpu per tasks used by each rules.
* "stdout": Where standard output for each files are written. 
* "stderr": Where standard error for each files are written

/!\ for stdout and stdout the name of the files contain the wildcards. As wildcards are not the same for all the rules keep:

- {wildcards.replicat_name} for default
- {wildcards.fastq_name} for aria2
- {wildcards.replicat_name_paired} for delete_trim_paired


Depending on your Job manager other parameters can be given (contact your sysadmin). 
We used:
* "ntasks": number of task per job
* "time": time wall for each rules
* "memory": memory for each rules (Be careful depending on cluster configuration asking more memory can request more cpu)
* "mail-type": send a mail at specific steps of a workflow
* "mail-user": where to send the mail

All information can be overridden for each rules.

/!\ thread for bowtie2 much match the one in snakemake_config !! /!\

### Annotation files

### Snakemake config
JSON file containing all information necessary to run the workflow. 
Examples are in 2.scripts/snakemake_configuration.
JSON structure should not be changed unless you are an expert Snakemake user.

#### Launch file

