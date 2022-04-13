Some technical details on Facets  

> - Sequencing bam files are provided by MSK-IMPACT.  
> - Reference and variant allele read counts are extracted at germline polymorphic sites catalogued in the dbSNP ant 1000 genome database
[dbSNP database](ftp://ftp.ncbi.nlm.nih.gov/snp/organisms/human_9606/VCF/00-common_all.vcf.gz)    
> - C++ code (snp-pileup) generate read counts files [snp-pileup](https://github.com/mskcc/facets/tree/master/inst/extcode)


database (∼ 1.9 million polymorphic positions fall in regions targeted by whole exome sequencing). C++ code (snp-pileup) to generate such read count files and instructions for
using it are available in extcode directory. This program generates csv file in which the first
4 columns are: Chromosome, Position, Ref and Alt. Then for each bam file 4 columns with
names File#R, File#A, File#E and File#D giving the counts of number of reads with the
ref allele, alt allele, errors (neither ref nor alt) and deletions in that position. The hashmark
(#) is the number in position of the file in the sequence of bam files given to the pileup
code. In the included data the ref and alt alleles were replaced with “N” and random noise
added to the SNP positions to deidentify the case.


