ahhhh I've gotten confused

### Turn .vcf into .geste
Is actually not simple

#### PGDSpider
download PGDSpider and unzip

```
java -Xmx1024m -Xms512m -jar ../../PGDSpider_3.0.0.0/PGDSpider3.jar
```
ig u can figure out from that where that jarfile is lol

```
java -Xmx1024m -Xms512m -jar ../../PGDSpider_3.0.0.0/PGDSpider3-cli.jar -inFile output_SNPcalling/filtered.recode.vcf -inFormat VCF -outFile .\bayescan_input.geste -outFormat GESTE_BAYE_SCAN
```
This made a template .spid file for me to fill in

Didn't really know the answers tbh
```
# spid-file generated: Tue Dec 01 10:12:05 NZDT 2026

# VCF Parser questions
PARSER_FORMAT=VCF

# Only output SNPs with a phred-scaled quality of at least:
VCF_PARSER_QUAL_QUESTION=
# Include a file with population definitions:
VCF_PARSER_POP_FILE_QUESTION=popmap.txt
# What is the ploidy of the data? (DIPLOID/HAPLOID)
VCF_PARSER_PLOIDY_QUESTION=DIPLOID
# Output genotypes as missing if the phred-scale genotype quality is below:
VCF_PARSER_GTQUAL_QUESTION=
# Do you want to include INDELS as STANDARD genetic markers? (TRUE/FALSE)
VCF_PARSER_INDEL_QUESTION=TRUE
# Do you want to include non-polymorphic SNPs? (TRUE/FALSE)
VCF_PARSER_MONOMORPHIC_QUESTION=TRUE
# Only output following individuals (ind1, ind2, ind4, ...):
VCF_PARSER_IND_QUESTION=
# Only input following regions (refSeqName:start:end, multiple regions: whitespace separated):
VCF_PARSER_REGION_QUESTION=
# Output genotypes as missing if the read depth of a position for the sample is below:
VCF_PARSER_READ_QUESTION=
# Take most likely genotype if "PL" or "GL" is given in the genotype field? (TRUE/FALSE)
VCF_PARSER_PL_QUESTION=TRUE
# Do you want to exclude loci with only missing data? (TRUE/FALSE)
VCF_PARSER_EXC_MISSING_LOCI_QUESTION=TRUE

# GESTE / BayeScan Writer questions
WRITER_FORMAT=GESTE_BAYE_SCAN

GESTE_BAYE_SCAN_WRITER_DATA_TYPE_QUESTION=SNP
```

### Actually run
```
java -Xmx1024m -Xms512m -jar PGDSpider_3.0.0.0/PGDSpider3-cli.jar -inFile ../Variant_calling/output_SNPcalling/filtered.recode.vcf -inFormat VCF
 -outFile TRYAGAIN_bayescan_input.geste -outFormat GESTE_BAYE_SCAN -spid VCF_GESTE_BAYE_SCAN.spid
```
Yes this is a stupid output file name HAHA

### Bayescan
```
#!/bin/bash -e
#SBATCH --job-name=bayescan # Job name (shows up in the queue)
#SBATCH --time=8:00:00      # Walltime (HH:MM:SS) 48h
#SBATCH --mem=4G            # Memory in MB
#SBATCH --cpus-per-task=2

module purge

module load BayeScan

bayescan_2.1 \
	-threads 4 \
	bayescan_input.geste

echo "bayescan finished"
```

```
#!/bin/bash -e
#SBATCH --job-name=nocut_bayescan_PO1000 # Job name (shows up in the queue)
#SBATCH --time=8:00:00      # Walltime (HH:MM:SS) 48h
#SBATCH --mem=1G            # Memory in MB
#SBATCH --cpus-per-task=4

module load Miniforge3/25.3.1-0
module purge && module load Miniforge3
source $(conda info --base)/etc/profile.d/conda.sh
export PYTHONNOUSERSITE=1
conda activate /nesi/nobackup/uoo03737/annabel/fish/env     
module purge

module load BayeScan

bayescan_2.1 \
-pr_odds 1000 \
	-threads 4 \
        -o NOCUT_bayescan_PO_1000 \
	TRYAGAIN_bayescan_input.geste

echo "bayescan finished"
```

#### Get positions of SNPs from VCF and then process in R

whatever FINAL_GENOME is
```
grep -v "^#" ../00_data/FINAL_GENOME.fa | cut -f 1,2,3 > positions_for_bayescan_results.txt
```
### R stuff
```

```

#### Also refilter VCF to make copy with only significant SNPs

will have made significant_only_bayescan_stats.txt in the R stuff from the Bayescan output

MAKE Sure YOU ARE USING the new filtered data
```
cut -f 3 significant_only_bayescan_stats.txt > sig_positions.txt

vcftools --vcf filtered.recode.vcf --snps sig_positions.txt --out filtered_bayescansig --recode
```

