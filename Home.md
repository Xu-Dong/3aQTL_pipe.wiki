# Welcome to the 3aQTL_pipe wiki!

## Before starting the pipeline
### Download test dataset
* RNA-seq alignment files in bam format (445 samples in total) can be publicly downloaded from Array-Express (https://www.ebi.ac.uk/arrayexpress/experiments/E-GEUV-1/)

* Genotype data in VCF4.1 files, can be also downloaded from Array-Express (https://www.ebi.ac.uk/arrayexpress/experiments/E-GEUV-1/)
* Refseq gene annotation file (hg19_refseq_whole_gene.bed) and refseq transcript id map to gene symbol (hg19_refseq_id_to_symbol.txt) both files can be downloaded from [UCSC table browser](https://genome.ucsc.edu/cgi-bin/hgTables).

**NOTE:** The RNA-seq data used in current pipeline were aligned to human reference genome version 19 (hg19), users reuse this pipeline in their own dataset should download correct version of reference genome consistent with their RNA-seq data.

### Prepare the environment
**1. Download and install the following softwares or scripts**
- [python3](https://repo.anaconda.com/archive/) 
```
wget -c https://repo.anaconda.com/archive/Anaconda3-5.3.0-Linux-x86_64.sh
bash Anaconda3-5.3.0-Linux-x86_64.sh
```
- [R-3.6.3](https://cran.r-project.org/)
```
conda install -c r r
```
- [r-dplyr](https://cran.r-project.org/)
```
conda install -c conda-forge r-dplyr
```
- [bioconductor-impute](https://bioconductor.org/packages/release/bioc/html/impute.html)
```
conda install -c bioconda Bioconductor-impute
```
- [Dapars2](https://github.com/3UTR/DaPars2/archive/refs/heads/master.zip)
```
git clone https://github.com/3UTR/DaPars2.git
```
- [bedtools](https://github.com/arq5x/bedtools2/releases)
```
conda install -c bioconda bedtools
```
- [vcftools](https://github.com/vcftools/vcftools)
```
conda install -c bioconda vcftools
```
- [PLINK1.9](https://www.cog-genomics.org/plink/1.9/)
```
conda install -c bioconda plink=1.90
```
- [samtools](http://www.htslib.org/)
```
conda install -c bioconda samtools
```
- [PEER](https://github.com/downloads/PMBio/peer/R_peer_source_1.3.tgz)
```
conda install -c bioconda r-peer
```
- [Matrix-eQTL](https://cran.r-project.org/)
```
conda install -c bioconda matrixeqtl
```
- [SuSieR](https://cran.r-project.org/)
```
# start R
R
# use the following R function to install the latest susieR
> remote::install_github("stephenslab/susieR")
```
- [3aQTL_pipe](https://github.com/Xu-Dong/3aQTL_pipe)
```
git clone 
```
**Quick Start**

*Required data list before starting this pipe*
| Data description | Example Data |
| --- | --- |
| RNA-seq alignment files (bam files) | The 89 bam files in GEUVADIS RNA-seq project (CEU subpopulation) |
| Genotype data in VCF format | The VCF files in GEUVADIS RNA-seq project |
| A text file contains all samples | sample_list.txt (in the 3aQTL_pipe repository) |
| A reference genome annotation (BED)| hg19_refseq_whole_gene.bed |
| ID mapping between Refseq ID and gene symbol| hg19_refseq_transcript2geneSymbol.txt |
| A text file contains VCF file(s) | vcfList.txt |

- Download 3'aQTL_pipe
```
# -- 1. Use git to get a clone of 3'aQTL_pipe
~$ git clone https://github.com/Xu-Dong/3aQTL_pipe.git
~$ cd 3aQTL_pipe

# -- 2. Move/copy the data in above table to 3aQTL_pipe (We provided "sample_list.txt", "hg19_refseq_whole_gene.bed", "hg19_refseq_transcript2geneSymbol.txt" and "vcfList.txt" for GEUVADIS dataset, Users need to copy corresponding bam files and VCF files into "3aQTL_pipe" directory)

```
After download all scripts of the pipeline from github, uncompress the zip file to the home directory of your sever and you will get a directory name of "3aQTL_pipe" which contains all source codes of this pipeline in a "src" directory.

We have put one release of scripts of Dapars2 in 3'aQTL_pipe "src" directory. For the latest version of Dapars2, please downloaded from github repository of [Dapars2](https://github.com/3UTR/DaPars2) and copy them to "src" to overwrite the existent scripts.

To make it easier to reuse all the codes in this repository for testing or analyzing other datasets, we recommend using the "3aQTL_pipe" directory as the workspace for your analysis. To follow this, you just need to put all your bam files into this place and a "sample_list.txt" and a "known_covariates.txt" file related to your dateset into this directory.



## Authors

Xudong Zou, Ruofan Ding, Wenyan Chen, Gao Wang, Shumin Cheng, Wei Li, Lei Li

Institute of Systems and Physical Biology, Shenzhen Bay Laboratory, Shenzhen 518055, China

## Citation
* Code and Execution:

[Ref TBD]

* The first 3'aQTL atlas of human tissues:

**An atlas of alternative polyadenylation quantitative trait loci contributing to complex trait and disease heritability**

Lei Li, Kai-Lieh Huang, Yipeng Gao, Ya Cui, Gao Wang, Nathan D. Elrod, Yumei Li, Yiling Elaine Chen, Ping Ji, Fanglue Peng, William K. Russell, Eric J. Wagner & Wei Li. ***Nature Genetics***,53,994-1005 **(2021)**. DOI:https://doi.org/10.1038/s41588-021-00864-5

https://www.nature.com/articles/s41588-021-00864-5

## Contact
For any issues, please create a GitHub Issue.