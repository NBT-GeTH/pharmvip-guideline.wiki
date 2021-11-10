# Welcome to the pharmvip-guideline wiki!

## Requirements for submitted VCF files
PharmVIP accepts VCF files that:
1. vcf or vcf.gz is required.
2. Are compliant with the VCF standard (https://samtools.github.io/hts-specs/VCFv4.2.pdf).
3. Include only specific SNVs and INDELs. In order to annotate a variant, we
need to know exactly what that variant is, so we cannot handle cases where the variant's sequence isn't specified. For example, we cannot annotate "NON_REF" variants:

```sh
#CHROM POS    ID REF ALT
chr1   10052  .  C   <NON_REF>
```

Or variants with an "N" in the ALT field:

```sh
#CHROM POS      ID REF ALT
chr22  30998425 .  C   CTTTTTNT
```

4. Include a valid genotype (GT) field for each variant entry
5. Do not include Copy Number Variants (CNVs) or Structural Variants (SVs). A
file containing SVs / CNVs would usually include a header like:
6. The files should contain the variants information on all sites in a sample genome to avoid missing positions. If file contain only variants that different from reference, missing position will be found. The files should be prepared with workflow following. 
