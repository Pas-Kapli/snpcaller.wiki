# Introduction

This is a description of the main commands followed in the [snpplet](https://github.com/ythaworn/snpplet) pipeline for short variant calling from NGS data.

# Preparation of reference genome

## Indexing

1. Indexing with samtools requires the reference genome in a fasta file format as input and it returns a binary file (`*.fai`) that contains information about the sequence names, lengths, and byte offsets within the reference genome file.


The command for it is the following:

```
$ samtools faidx ref-NW_021166489.fna
```


2. Indexing with `bwa` is necessary before running the `BWA` aligner to quickly map sequencing reads to the reference genome. It takes as  as input the reference genome in fasta file format and generates several auxiliary files in addition to the `*.bwt` file. \


The command for it is the following:


```
$ bwa index ref-NW_021166489.fna
```

3. The gatk creates a sequence dictionary (".dict" file) for a reference genome file given in fasta format. The reference genome file must be indexed with the `samtools faidx` tool before running `CreateSequenceDictionary`. The output file is needed for running `gatk`.

The command for it is the following:


```
$ gatk CreateSequenceDictionary -R ref-NW_021166489.fna -O ref-NW_021166489.fna.dict
```


The output is a sequence dictionary in a text file that contains metadata about the reference genome sequences, such as the sequence name, length, and location. The sequence dictionary is an important file that is often required by downstream tools that work with genomic data, such as alignment and variant calling tools.


# Processing and mapping of reads on genomes

## Filtering of reads with trimmomatic


1. Filtering low-quality reads and removing adapters with Trimmomatic


```
java -jar trimmomatic-0.39.jar PE -phred33 sub1m_SRR13997829_{1,2}.fastq.gz \
    sub1m_SRR13997829_1_paired.fastq.gz sub1m_SRR13997829_1_unpaired.fastq.gz \
    sub1m_SRR13997829_2_paired.fastq.gz sub1m_SRR13997829_2_unpaired.fastq.gz \
    ILLUMINACLIP:/d/home3/kaplipa/SOFTWARE/yuttapong-pipeline/data/adapters/TruSeq3-PE-2.fa:2:30:10 \
    ILLUMINACLIP:/d/home3/kaplipa/SOFTWARE/yuttapong-pipeline/data/adapters/NexteraPE-PE.fa:2:30:10 \
    SLIDINGWINDOW:4:20 MINLEN:50
```

Explanations:

1. PE - specifies that the input files contain paired-end reads.
2. -phred33 - specifies that the base quality scores are in Phred+33 format.
3. *_{1,2}.fastq.gz - specifies the input fastq files for both the forward and reverse reads.
4. *1_paired.fastq.gz and *_2_paired.fastq.gz - specify the output files for the paired reads, after trimming.
5. *1_unpaired.fastq.gz and *2_unpaired.fastq.gz - specify the output files for any unpaired reads, after trimming.
6. ILLUMINACLIP:adapters/TruSeq3-PE-2.fa:2:30:10 and ILLUMINACLIP:adapters/NexteraPE-PE.fa:2:30:10 - specifies the adapter sequences and trimming parameters for the Illumina TruSeq3-PE-2 and NexteraPE-PE adapter sets.
7. SLIDINGWINDOW:4:20 - specifies that sliding window trimming should be applied, with a window size of 4 and a minimum average quality score of 20.
8. MINLEN:50 - specifies that any reads that are shorter than 50 bases after trimming should be discarded.


## Mapping paired-end reads on the reference genome with bwa


The `bwa mem` algorithm works by seeding alignments with maximal exact matches (MEMs) and then extending seeds with the affine-gap Smith-Waterman algorithm. The output is written in a `sam` file. 

```
bwa mem -R "@RG\\tID:sub1m_SRR13997829\\tSM:sub1m_SRR13997829\\tPL:Illumina" -M ref-NW_021166489.fna sub1m_SRR13997829_{1,2}.fastq.gz > sam
```

The `-R` option is used to specify a read group header line for the input reads. The read group header line provides metadata about the sequencing run, including the sequencing platform, individual sample information etc. The read group header line is typically included in BAM files produced from the aligned reads and is used by downstream analysis tools for quality control and sample identification.

## Convert SAM to BAM files
SAM files are too large text files and it is better to be converted to the equivalent binary file format (BAM). In the below commands, the SAM file is converted to a BAM file where the fix mate information of the paired-end reads is recorded, then the reads are sorted by mapping position, and finally, the BAM file is indexed. 

```
samtools fixmate -O bam sam bam_fixmate
samtools sort -O bam -o bam_sort bam_fixmate
samtools index bam_sort
```

## Mark duplicate reads and calculate coverage

It is important to mark duplicate reads before variant calling to avoid biases this can be done with `gatk` as a preprocessing step. More details about duplicates can be found [here](https://gatk.broadinstitute.org/hc/en-us/articles/360037052812-MarkDuplicates-Picard-)

```
gatk --java-options "-Xmx1g" MarkDuplicates -I bam_sort -O markdup.bam -M bam_markdup_metrics.txt
samtools index markdup.bam
samtools coverage markdup.bam > coverage.txt
sed "s/ref-NW_021166489.fn/sub1m_SRR13997829/;s/#rname/id/" coverage.txt > ${id}_coverage.txt
```

After marking duplicates we use samtools to index the bam file as before and we can optionally also get the coverage per chromosome. The sed command replaces the headers of the file and renames it in case we run another sample in the same folder. 

## Call SNPs 


```
gatk HaplotypeCaller -R ref-NW_021166489.fna -I markdup.bam -O sub1m_SRR13997829.g.vcf.gz -ERC GVCF -ploidy 2 -mbq 20
```

# Jointly calling variants from multiple samples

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

## Filtering of low-quality SNPs


```
gatk VariantFiltration -R ref-NW_021166489.fna -V dbcohort -O joint_filt.vcf.gz -filter "QD < 2.0 || MQ < 40.0" --filter-name my-filters
```

1. `-R ref-NW_021166489.fna` Specifies the reference genome fasta file.
2. `-V gendb://dbcohor` the name of the GenomicsDB workspace created above. This allows the VariantFiltration tool to apply the filtering criteria to the samples stored in the GenomicsDB workspace.
3. `-O  joint_filt.vcf.gz` Specifies the output VCF file that will contain the filtered variants.
4. `--filter-expression "QD < 2.0 || MQ < 40.0"`: Specifies the filter expression. In this case, the expression includes three filter variants with QD < 2.0, variants with FS > 60.0, and variants with MQ < 40.0. This means that variants with a Quality by Depth (QD) value less than 2.0 or a Mapping Quality (MQ) value less than 40.0 will be filtered out. The || operator means "or".
5. `--filter-name "my_filters"`: Specifies a name for the filter that will be added to the FILTER field of the output VCF file. In this case, the name is "my_filters".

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


