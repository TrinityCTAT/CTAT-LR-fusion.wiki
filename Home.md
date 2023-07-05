# CTAT-LR-Fusion : Detect Fusion Transcripts from Long Reads (PacBio Iso-seq or ONT transcriptomes) 

CTAT-LR-Fusion is a component of the [Trinity Cancer Transcriptome Analysis Toolkit (CTAT)](https://github.com/NCIP/Trinity_CTAT/wiki) used for detecting fusion transcripts from long-read transcriptome sequencing data, including PacBio Iso-seq and Oxford Nanopore Technology sequenced transcriptomes.  If matched Illumina RNA-seq data are available, these can be leveraged as well for additional exploration and quantification of fusions initially detected via long reads.

# Installing CTAT-LR-Fusion

## Obtaining CTAT-LR-Fusion software

[Docker and Singularity](ctat_lr_fusion_docker_and_singularity) images are available and recommended.

If you would prefer to install from source code, download the latest 'FULL' release tarball from the CTAT-LR-Fusion release site. Unpack it, and run 'make' in the base installation directory.

## Obtaining and configuring the CTAT Genome Lib

The CTAT genome lib is the same used for other CTAT tools and can be downloaded from [ https://data.broadinstitute.org/Trinity/CTAT_RESOURCE_LIB/]( https://data.broadinstitute.org/Trinity/CTAT_RESOURCE_LIB/). The [ctat genome lib software compatibility matrix](https://github.com/STAR-Fusion/STAR-Fusion/wiki/STAR-Fusion-release-and-CTAT-Genome-Lib-Compatibility-Matrix) indicates the version of STAR to use if you have companion Illumina short reads.


