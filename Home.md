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
git clone https://github.com/Xu-Dong/3aQTL_pipe.git
```
## Quick Start

*Required data list before starting this pipe*
| Data description | Example Data |
| --- | --- |
| RNA-seq alignment files (bam files) | The 89 bam files in GEUVADIS RNA-seq project (CEU subpopulation) |
| Genotype data in VCF format | The VCF files in GEUVADIS RNA-seq project |
| A text file contains all samples | sample_list.txt (in the 3aQTL_pipe repository) |
| A reference genome annotation (BED)| hg19_refseq_whole_gene.bed |
| ID mapping between Refseq ID and gene symbol| hg19_refseq_transcript2geneSymbol.txt |
| A text file contains VCF file(s) | vcf_list.txt |
| A tab-delimited text file contains known covariates, e.g. gender| known_covariates.txt |

1. Download 3'aQTL_pipe and prepare required data files
```
# -- 1. Use git to get a clone of 3'aQTL_pipe
~$ git clone https://github.com/Xu-Dong/3aQTL_pipe.git
~$ cd 3aQTL_pipe

# -- 2. Move/copy the data in above table to 3aQTL_pipe 
If users want to test the pipeline on GEUVADIS dataset ("CEU" sub-population), you can use the "hg19_refseq_whole_gene.bed", "hg19_refseq_transcript2geneSymbol.txt" in the github repository and prepare a "sample_list.txt" and a "vcf_list.txt" for the dataset according to the example files we provided in the github repository.

Note: the bam files in "sample_list.txt" and VCF file(s) in "vcfList.txt" should including path. 
For example:
sample1_id  /path/to/bam/sample1_id.bam # change "/path/to/bam/" to the location where you put bam files

/path/to/vcf/testdat.vcf # change "/path/to/vcf/" to the location where you put vcf files
```

2. Start the pipe
```
# 2.1 -- change directory to 3aQTL_pipe and check the required data files existing
cd 3aQTL_pipe

# 2.2 -- prepare input data for Dapars2
bash ./src/bam2wig.sh sample_list.txt 8 # the second integer (8) denotes the number of threads will be used for parallel processing

bash ./src/extract_sequencing_depth.sh sample_list.txt ./wig 8 wigFile_and_readDepth.txt

python ./src/DaPars_Extract_Anno.py -b hg19_refseq_whole_gene.bed -s hg19_refseq_transcript2geneSymbol.txt -o refseq_3utr_annotation.bed

cat refseq_3utr_annotation.bed | cut -f 1|sort|uniq |grep -v “MT” > chrList.txt 

python ./src/generate_configure_for_Dapars2.py  \
--annotation_3utr refseq_3utr_annotation.bed \
--wigFile_depth wigFile_and_readDepth.txt \
--coverage_threshold 15 \
--threads 8

# 2.3 -- run Dapars2 analysis on each chromosome
python ./src/Dapars2_Multi_Sample.py Dapars2_running_configure.txt chr1 # repeat this command with other chromosomes or do it parallelly

# 2.3 -- alternatives: run Dapars2 analysis on all chromosomes 
python ./src/DaPars2_Multi_Sample_Multi_Chr.py Dapars2_running_configure.txt chrList.txt # process all chromosomes in "chrList.txt"

# 2.4 -- merge Dapars2 results on individual chromosomes into one
Rscript ./src/merge_dapars2_res_by_chr.R Dapars2_out sample_list.txt chrList.txt # "Dapars2_out" is the prefix of Dapars2 output setting by "generate_configure_for_dapars2.py" in step 2.2


# 2.5 -- prepare genotype matrix for Matrix-eQTL
bash ./src/prepare_genotype_matrix_for_matrixEQTL.sh vcf_list.txt 0.05 sample_list.txt hg19 # "0.05" denotes the MAF cutoff for filtering common variants

```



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