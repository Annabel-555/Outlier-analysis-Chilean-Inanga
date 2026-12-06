### minimap2
minimap2 aligns reads to reference
This used minimap2 2.31 and samtools 1.21 I think

```
#!/bin/bash -e
#SBATCH --job-name=Gmac_minimap # Job name (shows up in the queue)
#SBATCH --time=20:00:00      # Walltime (HH:MM:SS) 48h
#SBATCH --mem=32G            # Memory in MB
#SBATCH --cpus-per-task=16

module load Miniforge3/25.3.1-0
module purge && module load Miniforge3
source $(conda info --base)/etc/profile.d/conda.sh
export PYTHONNOUSERSITE=1
conda activate /nesi/nobackup/uoo03737/annabel/summer26/conda_envs/bioTools
module load SAMtools

minimap2 \
    -t 16 -ax map-hifi \
    hifiasm/Gmac_full.p_ctg.fa Gmac_hifi_reads.fq.gz \
    --secondary=no | samtools sort -m 5G -o asm_minimap_align.bam -T temp.ali \
    2> minimap2_errors.log

echo "alignment and file conversion complete"

#minimap maps raw reads to asm, samtools converts to sorted bam?
```

### stats for mapped reads
purge_dups was 1.2.5

```
module load purge_dups
module load minimap2/2.30-GCC-12.3.0
pbcstat Gmac_aln.paf #produces PB.base.cov and PB.stat files
calcuts PB.stat > cutoffs 2>calcults.log

[M::calcuts] Find 14 peaks
[M::calcuts] Merge local peaks and valleys: 3 peaks remain
[M::calcuts] Remove peaks and valleys less than 5: 3 peaks remain
[M::calcuts] Use top 3 frequent read depth
[M::calcuts] Found a valley in the middle of the peaks, use two-peak mode
```
IDK what that's for

### split assembly and do self-self alignment

```
split_fa Gmac_full.p_ctg.fa > Gmac_asm.split
minimap2 -xasm5 -DP Gmac_asm.split Gmac_asm.split | gzip -c - > Gmac_asm.split.self.paf.gz
```

### Purge dups
```
purge_dups -2 -T cutoffs -c PB.base.cov Gmac_asm.split.self.paf.gz > dups.bed 2> purge_dups.log
```

Get seqs
```
get_seqs -e dups.bed Gmac_full.p_ctg.fa

Output
[W::get_seqs_core] ptg000005l 1528217 1604496 is skipped
[W::get_seqs_core] ptg000048l 50506 63216 is skipped
```

hap.fa contains the purged sequences identified as haplotigs

```
module load gfastats
gfastats hap.fa

+++Assembly summary+++: 
# scaffolds: 340
Total scaffold length: 27838231
Average scaffold length: 81877.15
Scaffold N50: 153696
Scaffold auN: 1550826.74
Scaffold L50: 15
Largest scaffold: 5722684
Smallest scaffold: 15543
# contigs: 340
Total contig length: 27838231
Average contig length: 81877.15
Contig N50: 153696
Contig auN: 1550826.74
Contig L50: 15
Largest contig: 5722684
Smallest contig: 15543
# gaps in scaffolds: 0
Total gap length in scaffolds: 0
Average gap length in scaffolds: 0.00
Gap N50 in scaffolds: 0
Gap auN in scaffolds: 0.00
Gap L50 in scaffolds: 0
Largest gap in scaffolds: 0
Smallest gap in scaffolds: 0
Base composition (A:C:G:T): 7046761:6829210:6851685:7110575
GC content %: 49.14
# soft-masked bases: 0
# segments: 340
Total segment length: 27838231
Average segment length: 81877.15
# gaps: 0
# paths: 340

purged.fa is the full assembly purged of haplotigs/duplicate sequence

+++Assembly summary+++: 
# scaffolds: 282
Total scaffold length: 602667867
Average scaffold length: 2137120.10
Scaffold N50: 6973235
Scaffold auN: 8244395.63
Scaffold L50: 26
Largest scaffold: 19572184
Smallest scaffold: 14692
# contigs: 282
Total contig length: 602667867
Average contig length: 2137120.10
Contig N50: 6973235
Contig auN: 8244395.63
Contig L50: 26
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
Base composition (A:C:G:T): 169509395:131919035:132005006:169234431
GC content %: 43.79
# soft-masked bases: 0
# segments: 282
Total segment length: 602667867
Average segment length: 2137120.10
# gaps: 0
# paths: 282
```

### Rerun BUSCO
```
#!/bin/bash -e

#SBATCH --job-name=purged_BUSCO
#SBATCH--ntasks=8
#SBATCH --cpus-per-task=8
#SBATCH --time=72:00:00
#SBATCH --mem=256G

module load Miniforge3/25.3.1-0
module purge && module load Miniforge3
source $(conda info --base)/etc/profile.d/conda.sh
export PYTHONNOUSERSITE=1
conda activate /nesi/nobackup/uoo03737/annabel/summer26/conda_envs/bioTools

module load BUSCO
busco -i purged.fa -m geno -c 8 -o Gmac_purged_BUSCO -l actinopterygii_odb12
```
Results
```
# BUSCO version is: 5.8.2
# The lineage dataset is: actinopterygii_odb12 (Creation date: 2026-05-22, number of genomes: 75, number of BUSCOs: 7207)
# Summarized benchmarking in BUSCO notation for file /nesi/nobackup/uoo03737/annabel/summer26/purged.fa
# BUSCO was run in mode: euk_genome_min
# Gene predictor used: miniprot

        ***** Results: *****

        C:96.2%[S:95.4%,D:0.8%],F:1.3%,M:2.4%,n:7207,E:3.5%
        6936    Complete BUSCOs (C)     (of which 246 contain internal stop codons)
        6875    Complete and single-copy BUSCOs (S)
        61      Complete and duplicated BUSCOs (D)
        97      Fragmented BUSCOs (F)
        174     Missing BUSCOs (M)
        7207    Total BUSCO groups searched

Assembly Statistics:
        282     Number of scaffolds
        282     Number of contigs
        602667867       Total length
        0.000%  Percent gaps
        6 MB    Scaffold N50
        6 MB    Contigs N50


Dependencies and versions:
        hmmsearch: 3.3
        bbtools: 39.01
        miniprot_index: 0.18-r281
        miniprot_align: 0.18-r281
        python: sys.version_info(major=3, minor=11, micro=3, releaselevel='final', serial=0)
        busco: 5.8.2
```

### LongStitch
```
#!/bin/bash -e
#SBATCH --job-name=longstitch # Job name (shows up in the queue)
#SBATCH --time=10:00:00      # Walltime (HH:MM:SS) 48h
#SBATCH --mem=8G
#SBATCH --cpus-per-task=8

module purge
module load LongStitch

longstitch run \
        draft=purged reads=Gmac_hifi_reads \
        t=8 \
        out_prefix=Gmac_longstitch \
        span=5 \ #or 10
        dist=1000 \ #or lower
        G=6e8 \
        longmap=hifi \
        2> longmap_err.log

echo "run complete"
```

```
+++Assembly summary+++: 
# scaffolds: 4305
Total scaffold length: 604375896
Average scaffold length: 140389.29
Scaffold N50: 4670308
Scaffold auN: 5771972.50
Scaffold L50: 39
Largest scaffold: 17619129
Smallest scaffold: 1
# contigs: 5899
Total contig length: 602280188
Average contig length: 102098.69
Contig N50: 918445
Contig auN: 1307506.31
Contig L50: 173
Largest contig: 5781279
Smallest contig: 1
# gaps in scaffolds: 1594
Total gap length in scaffolds: 2095708
Average gap length in scaffolds: 1314.75
Gap N50 in scaffolds: 3119
Gap auN in scaffolds: 4651.22
Gap L50 in scaffolds: 172
Largest gap in scaffolds: 15508
Smallest gap in scaffolds: 20
Base composition (A:C:G:T): 169390274:131843290:131908835:169137789
GC content %: 43.79
# soft-masked bases: 102
# segments: 5899
Total segment length: 602280188
Average segment length: 102098.69
# gaps: 1594
# paths: 4305
```
Same as Ash that sucks so am not going to use it
