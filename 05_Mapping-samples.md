got the SRA files using prefetch

### Convert to fastq
```
module load SAMtools
fasterq-dump --split-files *.sra
```

### fastqc and multiqc


### Trimmomatic 
found the adapter through fastqc
```
#!/bin/bash -e

#SBATCH--job-name=Resident_trimmomatic
#SBATCH--cpus-per-task=4
#SBATCH--mem=16G
#SBATCH--time=02:00:00

module load Miniforge3/25.3.1-0
module purge && module load Miniforge3
source $(conda info --base)/etc/profile.d/conda.sh
export PYTHONNOUSERSITE=1

conda activate /nesi/nobackup/uoo03737/annabel/summer26/conda_envs/bioTools

for file in Resident/*_1.fastq ; do
java -jar ../../conda_envs/bioTools/share/trimmomatic-0.40-0/trimmomatic.jar SE -phred33 "$file" "${file%.*}_trimmo.fastq" -threads 2 ILLUMINACLIP:/home/hanan251/00_nesi_projects/uoo03737_nobackup/annabel/summer26/conda_envs/bioTools/share/trimmomatic-0.40-0/adapters/TruSeq3-SE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36
done
```

### Redo fastqc and multiqc
```
for file in Estuarine/*trimmo.fastq; do
fastqc --memory 5000 "$file" 
done

multiqc .
```

followed https://github.com/ldutoit/RAD_snakemake/blob/main/Snakefile

### minibwa

first need to index the genome
```
minibwa index purged_masked.fa
```

mapped them to reference with minibwa
```
#!/bin/bash -e

#SBATCH--job-name=estuarine_bwa
#SBATCH--mem=8G
#SBATCH--time=02:00:00
#SBATCH--ntasks=8
#SBATCH--cpus-per-task=2

module load Miniforge3/25.3.1-0
module purge && module load Miniforge3
source $(conda info --base)/etc/profile.d/conda.sh
export PYTHONNOUSERSITE=1

conda activate /nesi/nobackup/uoo03737/annabel/summer26/conda_envs/bioTools

for file in *_trimmo.fastq; do
minibwa map -t8 ../../../ref.fa "$file" > "${file%.*}_bwa_output.sam"
done
```

### samtools sort
```
#!/bin/bash -e

#SBATCH--job-name=estuarine_sort
#SBATCH--mem=4G
#SBATCH--time=02:00:00
#SBATCH--cpus-per-task=2

module load Miniforge3/25.3.1-0
module purge && module load Miniforge3
source $(conda info --base)/etc/profile.d/conda.sh
export PYTHONNOUSERSITE=1

conda activate /nesi/nobackup/uoo03737/annabel/summer26/conda_envs/bioTools

for file in *_bwa_output.sam; do
samtools sort -O bam "$file" > "${file%.*}_sorted.bam"
done
```
