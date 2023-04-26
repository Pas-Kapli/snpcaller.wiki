Notes.

* masking or not of indels?

* quality score filtering, Jiayi uses the `-S` option to maintain the site and mask it instead of deleting it. 

* Do the data compilation for subsets of the genome otherwise they might be too long files to manage. E.g. per chromosome?

* Sample code by Jiayi for building consensus sequences per individual (-s) included in the vcf file:
```
    bcftools consensus joint-vcf-file \
    -s $indiv \
    -I \
    -M 'N' \
    -m some-regions-provided-in-bed-file --mask-with "N" \
    -m some-regions-provided-in-bed-file --mask-with "-" \
    -o $subset/$consensus/$indiv.$subset.fa

```