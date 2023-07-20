# CTAT-LR-Fusion : Detect Fusion Transcripts from Long Reads (PacBio Iso-seq or ONT transcriptomes) 

CTAT-LR-Fusion is a component of the [Trinity Cancer Transcriptome Analysis Toolkit (CTAT)](https://github.com/NCIP/Trinity_CTAT/wiki) used for detecting fusion transcripts from long-read transcriptome sequencing data, including PacBio Iso-seq and Oxford Nanopore Technology sequenced transcriptomes.  If matched Illumina RNA-seq data are available, these can be leveraged as well for additional exploration and quantification of fusions initially detected via long reads.

>CTAT-LR-Fusion was developed in the Broad Institute's [Methods Development Laboratory (MDL)](https://methodsdevlab.org/) for characterizing long read transcriptome sequences such as derived from [MAS-seq](https://www.pacb.com/products-and-services/applications/rna-sequencing/single-cell-rna-sequencing/).

# CTAT-LR-Fusion: How it works

<img src="images/CTAT-LR-Fusion_HowItWorks.png" width=700 />


# Installing CTAT-LR-Fusion

## Obtaining CTAT-LR-Fusion software

[Docker and Singularity](ctat_lr_fusion_docker_and_singularity) images are available and recommended.

If you would prefer to install from source code, download the latest 'FULL' release tarball from the CTAT-LR-Fusion [release site](https://github.com/TrinityCTAT/CTAT-LR-fusion/releases). Unpack it, and run 'make' in the base installation directory.

There are likely other dependencies that you may require. The full installation for a full stack of dependencies is shown in [this Dockerfile](https://github.com/TrinityCTAT/CTAT-LR-fusion/blob/main/Docker/Dockerfile).  You can probably just get away with the following if you're only running long reads through:

    pip install pandas igv-reports pysam



## Obtaining and configuring the CTAT Genome Lib

The CTAT genome lib is the same used for other CTAT tools and can be downloaded from [ https://data.broadinstitute.org/Trinity/CTAT_RESOURCE_LIB/]( https://data.broadinstitute.org/Trinity/CTAT_RESOURCE_LIB/). The [ctat genome lib software compatibility matrix](https://github.com/STAR-Fusion/STAR-Fusion/wiki/STAR-Fusion-release-and-CTAT-Genome-Lib-Compatibility-Matrix) indicates the version of STAR to use if you have companion Illumina short reads.  

### Configuring the CTAT Genome Lib for CTAT-LR-Fusion

The ctat-LR-fusion software comes with a customized version of minimap2 named ctat-minimap2, and CTAT-LR-Fusion requires a minimap2 index of the reference genome. To build this, initially run ctat-LR-fusion like so:

    ctat-LR-fusion -T long_reads.fastq.gz \
                   --genome_lib_dir  /path/to/ctat_genome_lib_build_dir \
                   --prep_reference

and it will first build the minimap2 genome index before running ctat-LR-fusion to find fusion transcripts.

>If you run with --prep_reference_only, it will stop after building the index.

>For future runs, drop the --prep_reference argument, as the index only needs to be built once.  If you forget, no worries. It'll only build it once anyway.


# Running CTAT-LR-Fusion

Once you have the ctat genome lib installed and configured as above.

For long reads, you need either a FASTA or FASTQ formatted file.  Then, run ctat-LR-fusion like so:

    ctat-LR-fusion -T long_reads.fastq.gz \
                   --genome_lib_dir  /path/to/ctat_genome_lib_build_dir 

>If you have the ctat genome lib dir set up as an environmental variable CTAT_GENOME_LIB, then you don't need to specify --genome_lib_dir, and only need to specify -T for the long reads.  

>If you have reads that align to the reference genome with <90% sequence identity, adjust the --min_per_id parameter (default: 90) accordingly.


## Includuing Illumina RNA-seq

If you additionally have Illumina RNA-seq for the sample, you can include that as well like so:

    ctat-LR-fusion -T long_reads.fastq.gz \
                   --genome_lib_dir  /path/to/ctat_genome_lib_build_dir  \
                   --left_fq illumina_reads_1.fq \
                   --right_fq illumina_reads_2.fq

>ctat-LR-fusion does not find additional fusions based on short reads...  it will only additionally examine short read support for those fusion gene pairs initially detected via long read sequences. However, it will identify fusion splicing isoforms that are uniquely supported by Illumina short read data.


>See the full usage info (via --help or no parameters) for additional options and configurations.

# Fusion Outputs

The output files consist of the following:

- ctat-LR-fusion.fusion_predictions.tsv : the final fusion predictions including names for the evidence reads. See the .abridged version for simpler output lacking the read names.

- ctat-LR-fusion.fusion_inspector_web.html : the results in an interactive igv-reports for exploring the evidence supporting each fusion. Requires the --vis command line argument to ctat-LR-fusion.

>A preliminary list of fusions before any filtering is performed to generate the final list is provided as file 'ctat-LR-fusion.fusion_predictions.preliminary.tsv'.   This is useful for additional exploration and for troubleshooting purposes.

A screenshot of the interactive fusion html view is shown below:

<img src="images/LR_FI_example.png" />

In the image above, we have PacBio Iso-seq reads supporting the fusion, and below Illumina junction reads and spanning fragments that also support this fusion.  If you only have long reads, the Illumina tiers will simply be empty.  The different fusion breakpoints are evidence of alternatively spliced fusion transcripts from within the single sample.

# Questions, comments, etc?

Contact us via our google group: https://groups.google.com/forum/#!forum/trinity_ctat_users

