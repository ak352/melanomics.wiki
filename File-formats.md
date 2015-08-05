### Variants

#### Complete Genomics testvariants format
A tab-separated file with 1 header line with the fields - *variantId, chromosome, begin, end, varType, reference, alleles, xRef, <sample_id>*, followed by the variant entries. For example, the example file below contains 4 variants (1 homozygous and 3 heterozygous). 

    
`    variantId	chromosome	begin	end	varType	reference	alleleSeq	xRef	patient_2	`
    `3	1	13528	13529	snp	G	T		01	`
    `7	1	17459	17460	snp	G	T		01	`
    `14	1	109173	109174	snp	G	T		01	`
    `20	1	158206	158207	snp	C	A		11`	
    

The coordinate is 0-based. The column of the sample_id, in this case patient_2 contains the genotype, which could be 00 (no variant), 01 (heterozygous), 11 (homozygous), NN (fully no-call\*), 1N (1 allele no-call\*, 1 variant allele), 0N (1 allele no called, 1 non-variant allele).

\**no-call means that there was no reliable measurement of that location/ that allele in the genome*

#### [VCF](http://www.1000genomes.org/wiki/analysis/variant%20call%20format/vcf-variant-call-format-version-41)

### Alignments - [BAM file format](https://samtools.github.io/hts-specs/SAMv1.pdf)
### [BED format](https://genome.ucsc.edu/FAQ/FAQformat.html#format1)