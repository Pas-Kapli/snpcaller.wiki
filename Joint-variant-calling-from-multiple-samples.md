## Database with all samples 

The "GenomicsDBImport" tool reads in data from one or more VCF files and creates a GenomicsDB database by partitioning the data based on genomic position. The resulting database is then ready for use with downstream GATK tools, such as the "GenotypeGVCFs" tool, which can be used to perform joint genotyping of multiple samples. The output folder is not really readable it has to be further processed. 

```
gatk GenomicsDBImport -R ref-NW_021166489.fna --sample-name-map sample_map.txt --genomicsdb-workspace-path dbcohort -L NC_041329.1 --batch-size 200
```

1. `-R ref-NW_021166489.fna`: Specifies the reference genome fasta file.
2. `--sample-name-map sample_map.txt` Specifies a text file that maps sample IDs to their corresponding BAM/VCF files.
3. `--genomicsdb-workspace-path dbcohort` Specifies the path to the output directory where the GenomicsDB workspace will be created. The name of the workspace is "dbcohort".
4. `-L ref-NW_021166489.fna` Specifies the genomic interval(s) to import. In this case, it specifies the entire genome by using the reference genome fasta file as the interval input. It could have been something like `-L chr1:1000000-2000000` if we wanted to do a specific part of a genome. 
5.`--batch-size 200` This option determines how many samples are processed at a time before writing to disk. Larger batch size can increase performance but also requires more memory.

## Create the joint VCF file

Using the database created above `GenotypeGVCFs` can create the joint vcf file given the reference genome in fasta file. 

```
gatk GenotypeGVCFs -R ref-NW_021166489.fna -V gendb://dbcohort -O joint.vcf.gz -ploidy 2
```

## Filtering of low-quality SNPs and No SNP data


```
gatk VariantFiltration -R ref-NW_021166489.fna -V dbcohort -O joint_filt.vcf.gz -filter "QD < 2.0 || MQ < 40.0" --filter-name my-filters
```

1. `-R ref-NW_021166489.fna` Specifies the reference genome fasta file.
2. `-V gendb://dbcohor` the name of the GenomicsDB workspace created above. This allows the VariantFiltration tool to apply the filtering criteria to the samples stored in the GenomicsDB workspace.
3. `-O  joint_filt.vcf.gz` Specifies the output VCF file that will contain the filtered variants.
4. `--filter-expression "QD < 2.0 || MQ < 40.0"`: Specifies the filter expression. In this case, the expression includes three filter variants with QD < 2.0, variants with FS > 60.0, and variants with MQ < 40.0. This means that variants with a Quality by Depth (QD) value less than 2.0 or a Mapping Quality (MQ) value less than 40.0 will be filtered out. The || operator means "or".
5. `--filter-name "my_filters"`: Specifies a name for the filter that will be added to the FILTER field of the output VCF file. In this case, the name is "my_filters".

```
gatk SelectVariants -V joint_filt.vcf.gz -O joint_filtered.vcf.gz --exclude-filtered -select-type SNP
```

Explanations:
* `-V joint_filt.vcf.gz` Specifies the input VCF file called joint_filt.vcf.gz.
* `-O joint_filtered.vcf.gz` Specifies the output file name joint_filtered.vcf.gz.
* `--exclude-filtered` With this option GATK excludes any variants that have been previously filtered by a filter that has been applied to the original VCF file.
* `-select-type SNP` With this option GATK selects only variants of the SNP type, and exclude other types of variants such as insertions and deletions.

## Output VCF file format

```
#CHROM	        POS	ID	REF	ALT	QUAL	FILTER	INFO		                                                                                                FORMAT	  sub1m_SRR13997829	sub1m_SRR14009418
NC_041329.1	755	.	T	C	152.68	PASS	AC=4;AF=1.00;AN=4;DP=4;ExcessHet=0.0000;FS=0.000;MLEAC=3;MLEAF=0.750;MQ=60.00;QD=25.36;SOR=3.258	GT:AD:DP:GQ:PL	1/1:0,2:2:6:84,6,0	1/1:0,2:2:6:84,6,0
```
Similar format as described for the [vcf file before](https://github.com/Pas-Kapli/snpcaller/wiki/Genome-mapping-and-SNP-calling#output-vcf-file) but now there are two sample columns (i.e., as many samples as processed together).

## Summary of results

A summary of the SNP results can be created using the `bcftools`:

```
bcftools stats -F ref-NW_021166489.fna joint_filt.vcf.gz > joint_filtered_stats.txt
```

## Conversion of SNP data to an alignment

```
gatk VariantsToTable -V joint_filt.vcf.gz -O gt -F POS -GF GT
sed -i.tmp '1d' tmp
sed $'s/^/>/;s/.GT,/\\\n/g;s/,//g;s/[\.\*]/-/g' tmp > aln.fasta
```

GATK here extracts information about the genotype calls in a variant call format (VCF) file and outputs it into a table in the text file "gt".
The file looks like this:
```
POS     sub1m_SRR13997829.GT    sub1m_SRR14009418.GT
755     C/C     C/C
888     T/T     T/T
963     T/T     T/T
1526    T|T     T|T
1527    G|G     G|G
1528    C|C     C|C
1531    G|G     G|G
1535    AT|AT   AT|AT
1537    A|A     A|A
1542    C|C     C|C
1545    C|C     C|C
1548    A|A     A|A
1552    T|T     T|T
1553    ATCTTG|ATCTTG   ATCTTG|ATCTTG
1558    A|A     A|A
1561    A|A     A|A
1566    TCCG|TCCG       TCCG|TCCG
1567    C|C     C|C
1569    C|C     C|C
```
*Explanations:*

The first column, POS, contains the positions of each variant. The second and third columns, sub1m_SRR13997829.GT and sub1m_SRR14009418.GT, contain the genotype calls for two samples, identified by their sample IDs in the column headers.

The genotype calls are represented using the VCF format, where `|` or `\` separates the alleles for each sample. A single letter indicates that the sample is homozygous for that allele, while two different letters indicates that the sample is heterozygous. For example, in the first row, the genotype call for sample sub1m_SRR13997829 is C\C, which means that this sample is homozygous for the C allele at position 755. In the ninth row, the genotype call for sample sub1m_SRR13997829 is AT|AT, which means that this sample is heterozygous for an insertion at position 1535.
