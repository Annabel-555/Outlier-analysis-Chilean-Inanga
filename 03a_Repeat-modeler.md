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
