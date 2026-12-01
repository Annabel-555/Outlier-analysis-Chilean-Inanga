Hmmmm... didn't do this am I meant to do this
I think I am so will have to redo the SNP calling stuff.. we'll see what it changes

At some point I changed the name of the final assembly from purged.fa to ref.fa I THINK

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
#SBATCH --mem=128G            # Memory in MB
#SBATCH --cpus-per-task=128

module purge

module load RepeatModeler

RepeatModeler \
	-database GmacDB \
	-pa 128 \
	-LTRStruct \
	>& repeatmodeler_run.out
```

gonna do gfastats on that to see what it looks like
