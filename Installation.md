## Git pull code
```
git pull git@github.com:remap-cisreg/remap-pipeline.git
```

## Conda install


## Docker images install

Docker images are found on [Docker Hub](https://cloud.docker.com/u/benoitballester/repository/docker/benoitballester/remap-pipeline). 

**Repository list** on [DockerHub](https://cloud.docker.com/u/benoitballester/repository/list)

Pull all necessary images
```
docker pull benoitballester/remap_bowtie2:latest
docker pull benoitballester/remap_aria2:latest
docker pull benoitballester/remap_phantompeakqualtools:latest
docker pull benoitballester/remap_trimgalore:latest
docker pull benoitballester/remap_bedtools:latest
docker pull benoitballester/remap_samtools:latest
``` 

If you use singularity, you will need to convert them into singularity images. 
Please refer to [Sylabs.io](https://singularity.lbl.gov/docs-docker)