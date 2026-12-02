### Jellyfish
```
#!/bin/bash -e

#SBATCH --job-name=Jellyfish
#SBATCH --mem=15G
#SBATCH --cpus-per-task=10
#SBATCH --time=02:30:00

module load Jellyfish/2.3.0
jellyfish count -m 21 -s 100M -t 4 -C <(zcat cutadaptedGmac_hifi_reads.fq.gz)
jellyfish histo -t 4 mer_counts.jf > Gmac_reads.histo
```

### Genomescope2
Input Gmac_reads.histo into GenomeScope2:
http://genomescope.org/genomescope2.0/analysis.php?code=Z3N0pP5uS3c63ic3SLRA

For some reason Ash only used the first 500, results here http://genomescope.org/genomescope2.0/analysis.php?code=GtVUc2yySwK4q0xRJqQR

### BUSCO

I used the actinopterygii database like it seemed to say in the manual
```
#!/bin/bash -e

#SBATCH --job-name=BUSCO_prepurging
#SBATCH--ntasks=8
#SBATCH --cpus-per-task=4
#SBATCH --time=48:00:00
#SBATCH --mem=256G

module load Miniforge3/25.3.1-0
module purge && module load Miniforge3
source $(conda info --base)/etc/profile.d/conda.sh
export PYTHONNOUSERSITE=1
conda activate /nesi/nobackup/uoo03737/annabel/summer26/conda_envs/bioTools

module load BUSCO/5.8.2
busco -i Gmac_full.p_ctg.fa -m geno -c 8 -o Gmac_prepurg_BUSCO -l actinopterygii_odb12
```
Output
```
# BUSCO version is: 5.8.2 
# The lineage dataset is: actinopterygii_odb12 (Creation date: 2026-05-22, number of genomes: 75, number of BUSCOs: 7207)
# Summarized benchmarking in BUSCO notation for file /nesi/nobackup/uoo03737/annabel/summer26/hifiasm/Gmac_full.p_ctg.fa
# BUSCO was run in mode: euk_genome_min
# Gene predictor used: miniprot

	***** Results: *****

	C:96.6%[S:95.0%,D:1.6%],F:1.3%,M:2.1%,n:7207,E:3.6%	   
	6963	Complete BUSCOs (C)	(of which 248 contain internal stop codons)		   
	6848	Complete and single-copy BUSCOs (S)	   
	115	Complete and duplicated BUSCOs (D)	   
	96	Fragmented BUSCOs (F)			   
	148	Missing BUSCOs (M)			   
	7207	Total BUSCO groups searched		   

Assembly Statistics:
	598	Number of scaffolds
	598	Number of contigs
	630506098	Total length
	0.000%	Percent gaps
	6 MB	Scaffold N50
	6 MB	Contigs N50


Dependencies and versions:
	hmmsearch: 3.3
	bbtools: 39.01
	miniprot_index: 0.18-r281
	miniprot_align: 0.18-r281
	python: sys.version_info(major=3, minor=11, micro=3, releaselevel='final', serial=0)
	busco: 5.8.2
```



