# Description

This workflow creates non redudant files per TFs and Biotypes. From a ReMap like all files it creates a directory per TF and per Biotype. In those directories are a file containing all peaks file and a non redundant file for this feature. 
It also creates for each TF a Fasta file containing sequences where them bind.

# Quick Usage

This workflow use the outputs created by Snakefile ReMap Post-processing. 
It needs:
* A file listing all experiments (one experiment per line).
* The complete genome in Fasta format.

To run workflow:

For slurm 
> snakemake *(--use-singularity|--use-conda)* --singularity-args "-B /path/to/working_directory:/path/to/working_directory" --snakefile 2.scripts/snakefiles_workflow/Snakefile_remap_non_redundant.py --cluster-config 2.scripts/cluster_configuration/EXAMPLE_cluster_slurm.json --cluster "sbatch --job-name {cluster.job-name} -p {cluster.partition} --ntasks {cluster.ntasks} --cpus-per-task={cluster.thread}  -o {cluster.stdout} -e {cluster.stderr} --time {cluster.time}  --mem-per-cpu={cluster.memory} " --configfile 2.scripts/snakemake_configuration/EXAMPLE_Snakefile_config_remap.json --resources res=150 --cores *X*

For Torque
> snakemake *(--use-singularity|--use-conda)* --snakefile 2.scripts/snakefiles_workflow/Snakefile_remap_non_redundant.py --printshellcmds --cores *X* --cluster-config 2.scripts/cluster_configuration/EXAMPLE_cluster_torque.json --cluster "qsub -V -q {cluster.queue} -l nodes={cluster.node}:ppn={cluster.thread} -o {cluster.stdout} -e {cluster.stderr}" --configfile 2.scripts/snakemake_configuration/EXAMPLE_Snakefile_config_remap.json  --use-conda