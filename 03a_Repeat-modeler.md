Hmmmm... didn't do this am I meant to do this
I think I am so will have to redo the mapping and SNP calling stuff.. UGH

At some point I changed the name of the final assembly from purged.fa to ref.fa I THINK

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

### RepeatModeler
```
module load RepeatModeler
module load RepeatMasker

BuildDatabase -name GmacDB purged.fa
```

Run repeatmodeler

```
#!/bin/bash -e
#SBATCH --job-name=repeatmodeler # Job name (shows up in the queue)
#SBATCH --time=48:00:00      # Walltime (HH:MM:SS) 48h
#SBATCH --mail-user=hanan251@student.otago.ac.nz
#SBATCH --mem=64G            # Memory in MB
#SBATCH --cpus-per-task=32
#SBATCH--mail-user=hanan251@student.otago.ac.nz
#SBATCH--mail-type=BEGIN,END,FAIL

module purge

module load RepeatModeler

RepeatModeler \
        -database GmacDB \
        -pa 64 \
        -LTRStruct \
        >& repeatmodeler_run.out
```

### RepeatMasker
```
#!/bin/bash -e
#SBATCH --job-name=repeatmasker # Job name (shows up in the queue)
#SBATCH --time=15:00:00      # Walltime (HH:MM:SS) 48h
#SBATCH --mem=64G            # Memory in MB
#SBATCH --cpus-per-task=36

module load Miniforge3/25.3.1-0
module purge && module load Miniforge3
source $(conda info --base)/etc/profile.d/conda.sh
export PYTHONNOUSERSITE=1

conda activate /nesi/nobackup/uoo03737/annabel/summer26/conda_envs/bioTools
module purge

module load RepeatMasker

RepeatMasker \
        -xsmall
        -pa 36 \
        -gff \
        -lib consensi.fa.classified \
        -dir customMaskerOutput \
        purged.fa

echo "repeatmasking finished"
~
```

gonna do gfastats on that to see what it looks like

Then look at coverage?
```
samtools coverage polished_assembly.bam | awk 'NR>1{L=$3-$2+1;totL+=L;totD+=$7*L}END{print totD/totL}'
```
