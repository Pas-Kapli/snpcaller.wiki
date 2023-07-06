## Extract coding and non-coding sequence co-ordinates
Yuttapong's script:
```
./00-select-regions.sh
```

## Get non SNP co-ordinates in a bed file
Jiayi's script
```
bcftools view joint_filt.vcf.gz -i "type!=\"snp\"" | awk '!/^#/{OFS="\t"; print $1,$2-1,$2-1+length($4)}' | sed "s/NC_041312\.1/1/g" > masked.nonSNP.bed
```

## Get low complexity regions for chrom1 in bed file
```
cd /mnt/yanglab-nas/podarcis/ANNOTATION/logs
grep NC_041312 64176_Podarcis-muralis.out.gff | tail -n +2 | cut -f1,4,5 -d$'\t' | sed "s/NC_041312\.1/1/g" > chrom1-NC_041312.1-repeats.bed
```
## Get low coverage sites across samples in a bed file
```
python3 depth.py 
```
output: depth-output.bed

## Retrieve consensus per sample after masking for gaps, low complexity & low coverage sites
```
samtools faidx ../chrom1-NC_041312.1.fasta NC_041312.1:10-1000 | bcftools consensus joint_filt.vcf.gz -s SRR14009396 -I -M 'N' -m chrom1-NC_041312.1-repeats.bed --mask-with "N" -m masked.nonSNP.bed --mask-with "-" -m depth-output.bed --mask-with "N" -o XXX
```
check this: https://github.com/samtools/bcftools/issues/600