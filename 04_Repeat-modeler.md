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

### coverage
```
samtools coverage polished_assembly.bam | awk 'NR>1{L=$3-$2+1;totL+=L;totD+=$7*L}END{print totD/totL}'
```
Realign reads to the genome I assume. 
Nice. Could do jellyfish/genomescope too ig.
