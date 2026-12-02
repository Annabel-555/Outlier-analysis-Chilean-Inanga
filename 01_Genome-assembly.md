## Following Ash's code

### Convert to fastq
```
samtools/1.21
samtools fastq -@4 GmacPB1.hifi_reads.bam | pigz > Gmac_hifi_reads.fq.gz
```

### NanoComp
```
module load NanoComp/1.25.6
NanoComp --fastq Gmac_hifi_reads.fq.gz --names Gmac_PacBio_HiFi --outdir nanocomp_assembly_hifi
```

### Cutadapt

I was using conda way more than I needed I think lol. This used cutadapt/5.2
```
#!/bin/bash -e

#SBATCH --job-name=FULLcutadapt
#SBATCH --time=02:00:00
#SBATCH --cpus-per-task=8

module load Miniforge3/25.3.1-0
module purge && module load Miniforge3
source $(conda info --base)/etc/profile.d/conda.sh
export PYTHONNOUSERSITE=1
conda activate /nesi/nobackup/uoo03737/annabel/summer26/conda_envs/bioTools

cutadapt -b "AAAAAAAAAAAAAAAAAATTAACGGAGGAGGAGGA;min_overlap=35" \
-b "ATCTCTCTCTTTTCCTCCTCCTCCGTTGTTGTTGTTGAGAGAGAT;min_overlap=45" \
--discard-trimmed \
-o cutadaptedGmac_hifi_reads.fq.gz \
Gmac_hifi_reads.fq.gz \
-j 0 \
--revcomp \
-e 0.05
```
Cutadapt output
```
=== Summary ===

Total reads processed:               6,568,786
Reads with adapters:                         1 (0.0%)
Reverse-complemented:                        0 (0.0%)

== Read fate breakdown ==
Reads discarded as trimmed:                  1 (0.0%)
Reads written (passing filters):     6,568,785 (100.0%)

Total basepairs processed: 90,674,408,041 bp
Total written (filtered):  90,674,391,080 bp (100.0%)

=== Adapter 1 ===

Sequence: AAAAAAAAAAAAAAAAAATTAACGGAGGAGGAGGA; Type: variable 5'/3'; Length: 35; Trimmed: 0 times; Reverse-complemented: 0 times

=== Adapter 2 ===

Sequence: ATCTCTCTCTTTTCCTCCTCCTCCGTTGTTGTTGTTGAGAGAGAT; Type: variable 5'/3'; Length: 45; Trimmed: 1 times; Reverse-complemented: 0 times
1 times, it overlapped the 5' end of a read
0 times, it overlapped the 3' end or was within the read

Minimum overlap: 45
No. of allowed errors:
1-19 bp: 0; 20-39 bp: 1; 40-45 bp: 2

Overview of removed sequences (5')
length	count	expect	max.err	error counts
45	1	0.0	2	1



Overview of removed sequences (3' or within)
length	count	expect	max.err	error counts
```

I didn't keep track of how many resources were actually used sorry >_<

### Hifiasm assembly
```
#!/bin/bash -e
#SBATCH --job-name=Hifiasm # job name (shows up in the queue)
#SBATCH --time=48:00:00      # Walltime (HH:MM:SS) 48h
#SBATCH --mem=230G          # Memory in MB
#SBATCH --cpus-per-task=128

module load hifiasm/0.25.0-r726

hifiasm \
    -o hifiasm_Gmac_full \
    -t 128 \
    cutadaptedGmac_hifi_reads.fq.gz \
    2> test.log

echo "assembly done, starting conversion"

awk '/^S/{print ">"$2;print $3}' \
 hifiasm_Gmac_full.bp.p_ctg.gfa \
    > GMac_full.p_ctg.fa

echo "conversion done"
```
### gfastats
```
module load gfastats/1.3.6-GCC-11.3.0
gfastats GB_full.p_ctg.fa

+++Assembly summary+++: 
# scaffolds: 598
Total scaffold length: 630506098
Average scaffold length: 1054358.02
Scaffold N50: 6205541
Scaffold auN: 7954989.75
Scaffold L50: 28
Largest scaffold: 19572184
Smallest scaffold: 14692
# contigs: 598
Total contig length: 630506098
Average contig length: 1054358.02
Contig N50: 6205541
Contig auN: 7954989.75
Contig L50: 28
Largest contig: 19572184
Smallest contig: 14692
# gaps in scaffolds: 0
Total gap length in scaffolds: 0
Average gap length in scaffolds: 0.00
Gap N50 in scaffolds: 0
Gap auN in scaffolds: 0.00
Gap L50 in scaffolds: 0
Largest gap in scaffolds: 0
Smallest gap in scaffolds: 0
Base composition (A:C:G:T): 176556156:138748245:138856691:176345006
GC content %: 44.03
# soft-masked bases: 0
# segments: 598
Total segment length: 630506098
Average segment length: 1054358.02
# gaps: 0
# paths: 598
```



