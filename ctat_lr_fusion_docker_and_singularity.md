<a name='Docker'></a>
## Want to use Docker?

<img src="https://s3.amazonaws.com/media-p.slid.es/uploads/602799/images/3238125/moby.svg" width=200 />

We provide a Docker image that contains all software pre-installed for ctat-LR-fusion and it's available here: https://hub.docker.com/r/trinityctat/ctat_lr_fusion

If you have docker installed, you can pull the image like so:

    docker pull trinityctat/ctat_lr_fusion

Then run docker like so:

    docker run --rm -v `pwd`:/data -v /path/to/ctat_genome_lib_build_dir:/ctat_genome_lib \
         trinityctat/ctat_lr_fusion \
         ctat-LR-fusion -T /data/transcripts.fastq.gz \
                        --genome_lib_dir /ctat_genome_lib \
                        -o /data/ctat_LR_fusion_outdir

>Note, the current working directory is mounted as /data, and the path to the ctat genome lib is mounted as /ctat_genome_lib within the docker image, and so the command references data at these locations.

<a name='Singularity'></a>
## Want to use Singularity?

<img src="https://raw.githubusercontent.com/wiki/trinityrnaseq/trinityrnaseq/images/singularity_logo.png" width=200 >

Singularity is easier and safer to use than Docker, and is our preferred method for running ctat-LR-fusion. All modern releases of ctat-LR-fusion have a Singularity image (.simg) offered for download from our [ctat-LR-fusion Singularity Image Release Site](https://data.broadinstitute.org/Trinity/CTAT_SINGULARITY/ctat-LR-fusion/).  If you have [Singularity](https://sylabs.io/docs/) installed and the .simg file downloaded, you can run ctat-LR-fusion like so:

```
singularity exec -e -B `pwd` -B /path/to/ctat_genome_lib_build_dir \
        ctat-LR-fusion-v$version.simg \
        ctat-LR-fusion \
        -T transcripts.fastq.gz \
        --genome_lib_dir /path/to/ctat_genome_lib_build_dir
        
```