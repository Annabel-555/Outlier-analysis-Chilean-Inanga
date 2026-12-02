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
