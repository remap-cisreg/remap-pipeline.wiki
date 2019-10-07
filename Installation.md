## Git pull code
```
git pull git@github.com:remap-cisreg/remap-pipeline.git
```

## Conda install
```
conda install -c bioconda bowtie2
conda install -c bioconda samtools
conda install -c bioconda bedtools
conda install -c bioconda trim-galore 
conda install -c bioconda aria2
conda install -c bioconda phantompeakqualtools
conda install -c bioconda ucsc-bedtobigbed
```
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