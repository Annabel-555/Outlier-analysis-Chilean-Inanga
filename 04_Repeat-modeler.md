At some point I changed the name of the final assembly from purged.fa to ref.fa and then I changed it back lol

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
        -recoverDir RM_2206688.ThuDec31109262026 \
        -database GmacDB \
        -pa 64 \
        -LTRStruct \
        >& repeatmodeler_run.out
```

Finished! after a very long time.

### RepeatMasker
```
#!/bin/bash -e
#SBATCH --job-name=repeatmasker # Job name (shows up in the queue)
#SBATCH --time=15:00:00      # Walltime (HH:MM:SS) 48h
#SBATCH --mem=64G            # Memory in MB
#SBATCH --cpus-per-task=64

module purge

module load RepeatMasker

RepeatMasker \
        -xsmall \
        -pa 64 \
        -gff \
        -lib consensi.fa.classified \
        -dir customMaskerOutput \
        purged.fa

echo "repeatmasking finished"
~
```

-xsmall makes it a soft-masked genome which we want. 


### gfastats
```
module load gfastats
gfastats something.fa
```
Results
```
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
# soft-masked bases: 197905523
# segments: 282
Total segment length: 602667867
Average segment length: 2137120.10
# gaps: 0
# paths: 282
```

# purged.fa.masked is made which I then changed name to purged_masked.fa ! This one I used moving forwards

### coverage
```
samtools coverage polished_assembly.bam | awk 'NR>1{L=$3-$2+1;totL+=L;totD+=$7*L}END{print totD/totL}'
```
Realign reads to the genome I assume. 
Nice. Could do jellyfish/genomescope too ig.
