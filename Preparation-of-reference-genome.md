## Indexing

Indexing is necessary for downstream assembly and SNP calling analysis for saving computational time and memory. 

1. Indexing with samtools requires the reference genome in a fasta file format as input and it returns a binary file (`*.fai`) that contains information about the sequence names, lengths, and byte offsets within the reference genome file.


The command for it is the following:

```
$ samtools faidx ref-NW_021166489.fna
```

The output `*.fai` file is necessary for the `gatk CreateSequenceDictionary` in step 3. 

2. Indexing with `bwa` is necessary before running the `bwa` aligner to quickly map sequencing reads to the reference genome. It takes as input the reference genome in fasta file format and generates several auxiliary files in addition to the `*.bwt` file.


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

## Repeat modeling and masking

1. Repeat modelling: 

```
$ BuildDatabase  -name 64176_Podarcis-muralis -engine ncbi PodMur_1.0.fna
```

```
$ RepeatModeler -threads 10 -engine ncbi -database 64176_Podarcis-muralis 2>&1 | tee 00_repeatmodeler.lo
```


2. Repeat masking:

```
BuildDatabase -name 64176_Podarcis-muralis-families 64176_Podarcis-muralis-families.fa
```

```
RepeatMasker -a -e NCBI -lib 64176_Podarcis-muralis-families.fa -gff -pa 30 64176_Podarcis-muralis
```

python commands for converting gff file to bed file
```
import pandas as pd
import gff2bed
gff_data = pd.DataFrame(gff2bed.parse(GFF3_FILE))
gff_data.to_csv(FILE.bed, sep='\t')
```
_This only gives me coding sequences...??_