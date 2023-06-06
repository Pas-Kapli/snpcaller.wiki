Notes.

* masking or not of indels?

* quality score filtering, Jiayi uses the `-S` option to maintain the site and mask it instead of deleting it. 

* Do the data compilation for subsets of the genome otherwise they might be too long files to manage. E.g. per chromosome?

* Sample code by Jiayi for building consensus sequences per individual (-s) included in the vcf file:
```
    bcftools consensus joint-vcf-file \
    -s $indiv \
    -I \                                                    #variants in the form of IUPAC ambiguity codes determined from FORMAT/GT
    -M 'N' \                                                #Missing
    -m some-regions-provided-in-bed-file --mask-with "N" \
    -m some-regions-provided-in-bed-file --mask-with "-" \
    -o $indiv.con.fa

```



```
gatk VariantFiltration -R ref-NW_021166489.fna -V dbcohort -O joint_filt.vcf.gz -filter "QUAL > 100 && QD < 2.0 && MQ < 50.0 && DP > 288 && DP <792 && PL > 30" --filter-name my-filters
```