## Database with all samples 

The "GenomicsDBImport" tool reads in data from one or more VCF files and creates a GenomicsDB database by partitioning the data based on genomic position. The resulting database is then ready for use with downstream GATK tools, such as the "GenotypeGVCFs" tool, which can be used to perform joint genotyping of multiple samples. The output folder is not really readable it has to be further processed. 

```
gatk GenomicsDBImport -R ref-NW_021166489.fna --sample-name-map sample_map.txt --genomicsdb-workspace-path dbcohort -L NC_041329.1 --batch-size 200
```

1. `-R ref-NW_021166489.fna`: Specifies the reference genome fasta file.
2. `--sample-name-map sample_map.txt` Specifies a tab-delimited text file that maps sample IDs to their corresponding BAM/VCF files.
3. `--genomicsdb-workspace-path dbcohort` Specifies the path to the output directory where the GenomicsDB workspace will be created. The name of the workspace is "dbcohort".
4. `-L NC_041329.1` Specifies the genomic interval(s) to import. In this case, it specifies the entire NC_041329.1 record in the fasta file as the interval input. It could have been something like `-L chr1:1000000-2000000` if we wanted to do a specific part of a genome.
5. `--batch-size 200` This option determines how many samples are processed at a time before writing to disk. Larger batch size can increase performance but also requires more memory.

_it took three days for chrm1 of Podmur and 34 samples (single thread and default memory requirements)_

_An alternative to the `gatk GenomicsDBImport` is the `gatk CombineGVCFs` but it is expected to be [slower and suboptimal](https://sites.google.com/a/broadinstitute.org/legacy-gatk-forum-discussions/tutorials/11813-how-to-consolidate-gvcfs-for-joint-calling-with-genotypegvcfs)_

## Create the joint VCF file

Using the database created above `GenotypeGVCFs` can create the joint vcf file given the reference genome in fasta file. 

```
gatk GenotypeGVCFs -R ref-NW_021166489.fna -V gendb://dbcohort -O joint.vcf.gz -ploidy 2
```

## Filtering of low-quality SNPs and No SNP data


```
gatk VariantFiltration -R ref-NW_021166489.fna -V joint.vcf.gz -O joint_filt.vcf.gz -filter "QD < 2.0 || MQ < 40.0" --filter-name my-filters
```

1. `-R ref-NW_021166489.fna` Specifies the reference genome fasta file.
2. `-V gendb://dbcohor` the name of the GenomicsDB workspace created above. This allows the VariantFiltration tool to apply the filtering criteria to the samples stored in the GenomicsDB workspace.
3. `-O  joint_filt.vcf.gz` Specifies the output VCF file that will contain the filtered variants.
4. `--filter-expression "QD < 2.0 || MQ < 40.0"`: Specifies the filter expression (this is termed as "[hard filtering](https://gatk.broadinstitute.org/hc/en-us/articles/360035890471-Hard-filtering-germline-short-variants)"). In this case, the expression includes two filter variants with QD < 2.0, and variants with MQ < 40.0. This means that variants with a Quality normalized by Depth (QD) value less than 2.0 or a Mapping Quality (MQ) value less than 40.0 will be filtered out. The || operator means "or". Check [here](https://gatk.broadinstitute.org/hc/en-us/articles/360035890471-Hard-filtering-germline-short-variants) for some guidelines.
5. `--filter-name "my_filters"`: Specifies a name for the filter that will be added to the FILTER field of the output VCF file. In this case, the name is "my_filters".

Based on the `gatk` documentation it is not recommended to use the logical "||" instead it is advised to use the `-filter` parameter. Here is a filtering command according to the gatk guidelines [here](https://gatk.broadinstitute.org/hc/en-us/articles/360035531112--How-to-Filter-variants-either-with-VQSR-or-by-hard-filtering) and [here](https://gatk.broadinstitute.org/hc/en-us/articles/360035890471-Hard-filtering-germline-short-variants): 

```
gatk VariantFiltration \
-R ref-NW_021166489.fna -V joint.vcf.gz \
--filter-expression "QD < 2.0" --filter-name "QD2" \
--filter-expression "SOR > 3.0" --filter-name "SOR3" \
--filter-expression "FS > 60.0" --filter-name "FS60" \
--filter-expression "MQ < 40.0" --filter-name "MQ40" \
--filter-expression "MQRankSum < -12.5" --filter-name "MQRankSum-12.5" \
--filter-expression "ReadPosRankSum < -8.0" --filter-name "ReadPosRankSum-8" \
--output joint_filt.vcf.gz
```
In the next step, we convert the filtered records to null genotype (./.), this way we can later use the `bcftools consensus` and for these records it will add an "N". If we excluded the filtered records then bcftools would just use the reference state for these sites.

```
bcftools view joint_filt.vcf.gz | bcftools filter -e 'FILTER!="PASS"' -S . -O z -o joint_filt-nocall.vcf.gz
tabix joint-filtered-nocall.vcf.gz
```

This is what yuttapong was doing but he had another way of doing the consensus sequences:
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
