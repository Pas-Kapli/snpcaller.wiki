break genome file into individual chromosomes


get the accession numbers as given in the genome fasta file, for the pod data:

```
grep ">" PodMur_1.0.fna | grep chromosome | cut -f 1 -d" " | cut -f 2 -d">" > chromorosome-codes.txt
```

extract each chromosome sequence with `samtools faidx`
```
count=0; for i in `cat chromorosome-codes.txt`; do count=$(($count+1)); samtools faidx PodMur_1.0.fna $i > chrom${count}-${i}.fasta; done
```

get average read depth:
```
samtools depth alignment.bam | awk '{sum += $3} END {print sum/NR}'
```