# Processing and mapping of reads on genome

## Filtering of reads with trimmomatic


1. Filtering low-quality reads and removing adapters with Trimmomatic


```
java -jar trimmomatic-0.39.jar PE -phred33 -threads 10 sub1m_SRR13997829_{1,2}.fastq.gz \
    sub1m_SRR13997829_1_paired.fastq.gz sub1m_SRR13997829_1_unpaired.fastq.gz \
    sub1m_SRR13997829_2_paired.fastq.gz sub1m_SRR13997829_2_unpaired.fastq.gz \
    ILLUMINACLIP:/d/home3/kaplipa/SOFTWARE/yuttapong-pipeline/data/adapters/TruSeq3-PE-2.fa:2:30:10 \
    ILLUMINACLIP:/d/home3/kaplipa/SOFTWARE/yuttapong-pipeline/data/adapters/NexteraPE-PE.fa:2:30:10 \
    SLIDINGWINDOW:4:20 MINLEN:50
```

Explanations:

* `PE` - specifies that the input files contain paired-end reads.
* `-phred33` - specifies that the base quality scores are in Phred+33 format.
* `-threads` - specifies the number of threads to be used
* `*_{1,2}.fastq.gz` - specifies the input fastq files for both the forward and reverse reads.
* `*1_paired.fastq.gz` and `*_2_paired.fastq.gz` - specify the output files for the paired reads, after trimming.
* `*1_unpaired.fastq.gz` and `*2_unpaired.fastq.gz` - specify the output files for any unpaired reads, after trimming.
* `ILLUMINACLIP:adapters/TruSeq3-PE-2.fa:2:30:10` and `ILLUMINACLIP:adapters/NexteraPE-PE.fa:2:30:10` - specifies the adapter sequences and trimming parameters for the Illumina TruSeq3-PE-2 and NexteraPE-PE adapter sets.
* `SLIDINGWINDOW:4:20` - specifies that sliding window trimming should be applied, with a window size of 4 and a minimum average quality score of 20.
* `MINLEN:50` - specifies that any reads that are shorter than 50 bases after trimming should be discarded.


## Mapping paired-end reads on the reference genome with bwa


The `bwa mem` algorithm works by seeding alignments with maximal exact matches (MEMs) and then extending seeds with the affine-gap Smith-Waterman algorithm. The output is written in a `sam` file. 

```
bwa mem -R "@RG\\tID:sub1m_SRR13997829\\tSM:sub1m_SRR13997829\\tPL:Illumina" -c 100 -M -T 50 -M ref-NW_021166489.fna sub1m_SRR13997829_{1,2}_paired.fastq.gz > sam
```
* The `-R` option is used to specify a read group header line for the input reads. The read group header line provides metadata about the sequencing run, including the sequencing platform, individual sample information etc. The read group header line is typically included in BAM files produced from the aligned reads and is used by downstream analysis tools for quality control and sample identification.
* `-c 100` sets the maximum number of gap opens allowed during the alignment process. In BWA, gaps can occur due to insertions or deletions in the sequences being aligned. 
* `-M` is used to mark shorter split hits as secondary alignments. BWA can generate split alignments for reads that align partially to different regions of the reference genome. The -M option flags shorter split hits as secondary alignments, indicating that they may not represent the primary alignment for a read.
* `-T 50` sets the maximum edit distance for an alignment. Edit distance refers to the number of substitutions, insertions, and deletions required to transform a read to its alignment position. Alignments with a higher edit distance will be discarded. 

## Convert SAM to BAM files
SAM files are too large text files and it is better to be converted to the equivalent binary file format (BAM). In the below commands, the SAM file is converted to a BAM file where the fix mate information of the paired-end reads is recorded, then the reads are sorted by mapping position, and finally, the BAM file is indexed. 

```
samtools fixmate -O bam sam bam_fixmate
samtools sort -O bam -o bam_sort bam_fixmate
samtools index bam_sort
```

## Mark duplicate reads and calculate coverage

It is important to mark duplicate reads before variant calling to avoid biases in SNP calling; this can be done with `gatk` as a preprocessing step. More details about duplicates can be found [here](https://gatk.broadinstitute.org/hc/en-us/articles/360037052812-MarkDuplicates-Picard-)

```
gatk --java-options "-Xmx10g" MarkDuplicates -I bam_sort -O markdup.bam -M bam_markdup_metrics.txt
samtools index markdup.bam
samtools coverage markdup.bam > coverage.txt
sed "s/ref-NW_021166489.fn/sub1m_SRR13997829/;s/#rname/id/" coverage.txt > ${id}_coverage.txt
```

After marking duplicates we use samtools to index the bam file as before and we can optionally also get the coverage per chromosome. The sed command replaces the headers of the file and renames it in case we run another sample in the same folder. 

_The `MarkDuplicates` could alternatively be done with `samtools` with `samtools markdup bam_sort output.bam`. However, the command was throwing me an error when I tried it._

## Call SNPs with gatk


```
gatk HaplotypeCaller -R ref-NW_021166489.fna -I markdup.bam -O sub1m_SRR13997829.g.vcf.gz -ERC GVCF -ploidy 2 -mbq 20
```
**Explanations:**

* `-R ref-NW_021166489.fna` this specifies the reference genome file to which the sequencing reads were aligned.
* `-I markdup.bam` this specifies the input file, which is the aligned sequencing reads file in BAM format.
* `-O sub1m_SRR13997829.g.vcf.gz` this specifies the output file, which will contain the variant calls in compressed VCF format.
* `-ERC GVCF` this specifies the calling mode for HaplotypeCaller. In this case, it will generate a Genomic VCF (GVCF) file for each sample.
* `-ploidy 2` this sets the expected ploidy (number of sets of chromosomes) for the sample. In this case, it is set to 2, which is the default for diploid organisms like humans.
* `-mbq 20` this sets the minimum base quality score to use for calling variants. Any base with a quality score lower than 20 will be filtered out.

_This command besides the GVCF file also outputs an indexed file of the GVCF. This file is necessary for downstream analysis with gatk_

## Call SNPs with bcftools

```
bcftools mpileup --max-depth 1000000 --threads 10 -Ou --gvcf 0 -f ref-NW_021166489.fna -I markdup.bam | bcftools call --threads 10 -Ou -m --gvcf 0 -Ov --ploidy 2 -o sub1m_SRR13997829.g.vcf.gz
```

**Explanations:**

_**bcftools mpileup**_
* `-max-depth 1000000` Sets the maximum read depth per site to 1,000,000. This option limits the maximum number of reads considered at a variant site.
* `--threads 10` Specifies the number of threads to use for the computation. In this case, it is set to 10, indicating that 10 threads will be utilized for parallel processing.
* `-Ou` Outputs the results in an uncompressed BCF format.
* `-f ref-NW_021166489.fna` Specifies the reference genome (needs to be indexed) file to be used for the alignment.
* `-I markdup.bam` Specifies the input BAM file containing the aligned and marked duplicate reads (generated with gatk before).

_**bcftools call**_
* `-Ou` Outputs the results in an uncompressed BCF format.
* `-m` Enables multiallelic calling. This option allows multiple alternate alleles to be considered at variant sites.
* `-Ov` Specifies the output format as VCF (Variant Call Format).
* `--ploidy 2` Sets the ploidy of the samples to 2. This assumes a diploid organism where each sample has two sets of chromosomes.
* `-o sub1m_SRR13997829.g.vcf.gz` Specifies the output file name as "sub1m_SRR13997829.g.vcf.gz", where the variant calls will be written.

* _with `-v` in the `bcftools call` it will print to file only the variable positions_
* _to continue with the gatk analysis [GenomicsDBImport](https://github.com/Pas-Kapli/snpcaller/wiki/Joint-variant-calling-from-multiple-samples#database-with-all-samples) etc) indexing of the gvcf file is required:_

```
tabix sub1m_SRR13997829.g.vcf.gz
```


## Output GVCF file:

```
#CHROM	      POS	ID	REF	ALT	      QUAL	FILTER	INFO	FORMAT	              sub1m_SRR13997829
NC_041329.1	1	.	C	<NON_REF>	.	.	END=485	GT:DP:GQ:MIN_DP:PL	0/0:0:0:0:0,0,0
NC_041329.1	486	.	A	<NON_REF>	.	.	END=513	GT:DP:GQ:MIN_DP:PL	0/0:1:3:1:0,3,42
```

Explanations:
* `CHROM` The name of the chromosome or contig where the variant is located.
* `POS` The position of the variant on the chromosome or contig.
* `ID` The unique identifier for the variant (in this case, there is no identifier).
* `REF` The reference allele at the position. 
* `ALT` The alternate allele(s) at the position (in this case, it is <NON_REF> which indicates the presence of an unknown alternative allele).
* `QUAL` The variant quality score, which represents the confidence in the variant call (in this case, there is no quality score and it is represented as a dot).
* `FILTER` The filter status of the variant call (in this case, there is no filter status and it is represented as a dot).
* `INFO` Additional information about the variant, is provided as a semicolon-separated list of key=value pairs (in this case, there is a single INFO field: END, which indicates the end position of the variant).
* `FORMAT` The format of the genotype information for each sample (in this case, it is GT:DP:GQ:MIN_DP:PL, which stands for Genotype, Depth, Genotype Quality, Minimum Depth, and Phred-scaled Likelihood).

The genotype information for the sample is provided in the following column:

    Sample sub1m_SRR13997829: 0/0:1:3:1:0,3,42

The genotype information indicates that the sample has a homozygous reference genotype (0/0), where the reference allele A is present in two copies. The other fields provide additional information about the genotype, such as the depth (DP), genotype quality (GQ), minimum depth (MIN_DP), and likelihood (PL) scores. In this case, the genotype quality is 3 and the likelihoods for the different genotypes are 0, 3, and 42

[More information on the GVCF file](https://gatk.broadinstitute.org/hc/en-us/articles/360035531812-GVCF-Genomic-Variant-Call-Format)