## Extract coding sequence co-ordinates

## Extract non-coding sequence co-ordinates

## Define Loci 

## Pull consensus per sample given the co-ordinates
```
./00-select-regions.sh

bcftools view joint_filt.vcf.gz -i "type!=\"snp\"" | awk '!/^#/{OFS="\t"; print $1,$2-1,$2-1+length($4)}' | sed "s/NC_041312\.1/1/g" > masked.nonSNP.bed

#get low complexity regions for chrom1 in bed format
cd /mnt/yanglab-nas/podarcis/ANNOTATION/logs
grep NC_041312 64176_Podarcis-muralis.out.gff | tail -n +2 | cut -f1,4,5 -d$'\t' | sed "s/NC_041312\.1/1/g" > chrom1-NC_041312.1-repeats.bed

samtools faidx ../chrom1-NC_041312.1.fasta NC_041312.1:10-1000 | bcftools consensus joint_filt.vcf.gz -s SRR14009396 -I -M 'N' -m chrom1-NC_041312.1-repeats.bed --mask-with "N" -m masked.nonSNP.bed --mask-with "-" -o XXX
```
check this: https://github.com/samtools/bcftools/issues/600
```
samtools faidx ref [fast-entry]:from-to | bcftools consensus -I -M 'N' -m to-be-masked.bed -s INDIV -o ttt output2.vcf.gz
```