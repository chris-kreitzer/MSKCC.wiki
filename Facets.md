## Some technical details on Facets  

> - Sequencing bam files are provided by MSK-IMPACT.  
> - Reference and variant allele read counts are extracted at germline polymorphic sites catalogued in the dbSNP and 1000 genome database
[dbSNP database](ftp://ftp.ncbi.nlm.nih.gov/snp/organisms/human_9606/VCF/00-common_all.vcf.gz)    
> - C++ code (snp-pileup) generate read counts files [snp-pileup](https://github.com/mskcc/facets/tree/master/inst/extcode)

**Read count file consists of:**
- Chromosome, Position, Ref and Alt
- for each bam file: File#R, File#A, File#E and File#D giving the counts of number of reads with the
ref allele, alt allele, errors (neither ref nor alt) and deletions in that position.
- **NOTE**: The hashmark (#) is the number in position of the file in the sequence of bam files given to the pileup
code (e.g. File1R, File1A, etc.) first provided to snp-pileup function (either normal or tumor bam)

**snp-pileup example:**   
`snp-pileup -g -q15 -Q20 -P100 -r25,0 [vcf-file] [output-file] normal.bam tumor.bam`   

### Rule of thumb:
- look at logOR plot (if dots are not on the lines, the fit might be faulty); the lines follow expected copy number alterations given different purity estimates
- **balanced regions**: logOR ~ 0
- **IMbalanced regions**: logOR +/- 2  
- [HYPERSegmentation](https://github.com/mskcc/facets/issues/146#issue-522968810) an example -- increase cval if this is the case   
- The cellular fraction (cf) is fraction of tumor cells with that event i.e it is already corrected for tumor purity




