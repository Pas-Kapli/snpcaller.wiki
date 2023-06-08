## Extract coding sequence co-ordinates

## Extract non-coding sequence co-ordinates

## Define Loci 

## Pull consensus per sample given the co-ordinates
```
samtools faidx ref [fast-entry]:from-to | bcftools consensus -I -M 'N' -m to-be-masked.bed -s INDIV -o ttt output2.vcf.gz
```