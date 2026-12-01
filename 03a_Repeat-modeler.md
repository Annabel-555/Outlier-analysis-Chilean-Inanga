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

### RepeatModeler

This did NOT use the longstitch if you decide to do that you need to rerun from here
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
