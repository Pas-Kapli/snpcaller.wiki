## Preparation of reference genome

**Indexing:**

1. Indexing with samtools requires the reference genome in a fasta file format as input and it returns a binary file (`*.fai`) that contains information about the sequence names, lengths, and byte offsets within the reference genome file.


The command for it is the following:

```
$ samtools faidx ref-NW_021166489.fna
```


2. Indexing with bwa is necessary before running the `BWA` aligner to quickly map sequencing reads to the reference genome. It takes as  as input the reference genome in fasta file format and generates several auxiliary files in addition to the `*.bwt` file. \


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

```
bwa mem -R "@RG\\tID:sub1m_SRR13997829\\tSM:sub1m_SRR13997829\\tPL:Illumina" -M ref-NW_021166489.fna sub1m_SRR13997829_{1,2}.fastq.gz > sam
```

The `-R` option is used to specify a read group header line for the input reads. The read group header line provides metadata about the sequencing run, including the sequencing platform, sequencing center, library preparation protocol, and individual sample information. The read group header line is typically included in BAM files produced from the aligned reads and is used by downstream analysis tools for quality control and sample identification.

