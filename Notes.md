Notes.

```
gatk VariantFiltration -R ref-NW_021166489.fna -V dbcohort -O joint_filt.vcf.gz -filter "QUAL > 100 && QD < 2.0 && MQ < 50.0 && DP > 288 && DP <792 && PL > 30" --filter-name my-filters
```

