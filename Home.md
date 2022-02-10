Welcome to the 3aQTL_pipe wiki!


Herein we will describe detailly the steps for detecting common genetics associated with APA usage.


# Before starting the pipeline
## Download RNA-seq data (alignment files) of lymphoblastoid cell lines (LCL) from 445 individuals and corresponding genotype information
* RNA-seq alignment files in bam format (445 samples in total) can be publicly downloaded from Array-Express (https://www.ebi.ac.uk/arrayexpress/experiments/E-GEUV-1/)

* Genotype data in VCF4.1 files, can be also downloaded from Array-Express (https://www.ebi.ac.uk/arrayexpress/experiments/E-GEUV-1/)
* Refseq gene annotation file (hg19_refseq_whole_gene.bed) and refseq transcript id map to gene symbol (hg19_refseq_id_to_symbol.txt) both files can be downloaded from UCSC table browser.
***NOTE: *** The RNA-seq data used in current pipeline were aligned to human reference genome version 19 (hg19), users reuse this pipeline in their own dataset should download correct version of reference genome consistent with their RNA-seq data.

## Prepare the environment
* Download and install the following softwares or scripts
- [python2](https://repo.anaconda.com/archive/)
- [R-3.6.3](https://cran.r-project.org/)
- [Dapars2](https://github.com/3UTR/DaPars2/archive/refs/heads/master.zip)
- [bedtools](https://github.com/arq5x/bedtools2/releases)
- [vcftools](https://github.com/vcftools/vcftools)
- [PLINK1.9](https://www.cog-genomics.org/plink/1.9/)
- [samtools](http://www.htslib.org/)
- [PEER](https://github.com/downloads/PMBio/peer/R_peer_source_1.3.tgz)
- [Matrix-eQTL](https://cran.r-project.org/)
- [SuSieR](https://cran.r-project.org/)

* Build a workspace for your project (optional)
To make it easier to reuse all the codes in this repository for your analysis, we recommend build a workspace for your execution of this pipeline following the code below.
```
> cd $HOME # change to home directory
> mkdir Project_XXX # change XXX to user defined project name
> cd Project_XXX # change path to the built root directory
> mkdir input output src matrix-eqtl susieR_analysis
```
***NOTE:*** We use pseudo-path in all the codes in src/ of this repository. To reuse the codes for other data sources, users should modify the pathes to their own in each script if required. 