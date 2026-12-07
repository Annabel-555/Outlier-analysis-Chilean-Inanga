### Variant calling
have to mkdir output_SNPcalling first

```
#!/bin/bash -e
#SBATCH--job-name=SNP_calling
#SBATCH--cpus-per-task=4
#SBATCH--time=12:00:00
#SBATCH--mem=24G

#!/bin/bash

module load Miniforge3/25.3.1-0
module purge && module load Miniforge3
source $(conda info --base)/etc/profile.d/conda.sh
export PYTHONNOUSERSITE=1
conda activate /nesi/nobackup/uoo03737/annabel/envs

module load Stacks

ref_map.pl --samples . --popmap popmap.txt -o output_SNPcalling -T 8 -X "populations:--vcf"
```

### Rule filtering
```
vcftools --vcf populations.snps.vcf --max-missing 0.8 --maf 0.0001 --recode --out filtered
vcftools --vcf filtered.recode.vcf --missing-indv --out filtered
```
```
sort -k 4n filtered.imiss
```
They seemed good to me like they were all better than the ones that Ash filtered out soo just moved on

