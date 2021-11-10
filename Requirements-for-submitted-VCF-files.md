## Requirements for submitted VCF files
PharmVIP accepts VCF files that:
#### 1. vcf or vcf.gz is required.
#### 2. Are compliant with the VCF standard (https://samtools.github.io/hts-specs/VCFv4.2.pdf).
#### 3. Include only specific SNVs and INDELs. In order to annotate a variant, we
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

#### 4. Include a valid genotype (GT) field for each variant entry
#### 5. Do not include Copy Number Variants (CNVs) or Structural Variants (SVs). A
file containing SVs / CNVs would usually include a header like:
#### 6. The files should contain the variants information on all sites in a sample genome to avoid missing positions. If file contain only variants that different from reference, missing position will be found. To ensure that the package run properly. The input file should be processed as described below. 

The GVCF file should look like this:
```
#CHROM	POS	ID	REF	ALT	QUAL	FILTER	INFO	FORMAT	NA12878
chr1	97077743	.	T	.	135.82	.	DP=36	GT:AD:DP:RGQ	0/0:36,0:36:99
chr1	97077744	.	T	.	135.82	.	DP=36	GT:AD:DP:RGQ	0/0:36,0:36:99
chr1	97077745	.	T	.	135.82	.	DP=36	GT:AD:DP:RGQ	0/0:36,0:36:99
chr1	97077746	.	A	.	135.82	.	DP=36	GT:AD:DP:RGQ	0/0:36,0:36:99
chr1	97077747	.	A	.	135.82	.	DP=36	GT:AD:DP:RGQ	0/0:36,0:36:99
chr1	97077748	.	A	.	135.82	.	DP=36	GT:AD:DP:RGQ	0/0:36,0:36:99
chr1	97077749	.	A	.	135.82	.	DP=36	GT:AD:DP:RGQ	0/0:36,0:36:99
chr1	97077750	.	T	.	135.82	.	DP=36	GT:AD:DP:RGQ	0/0:36,0:36:99
chr1	97077751	.	G	.	135.82	.	DP=36	GT:AD:DP:RGQ	0/0:36,0:36:99
chr1	97077752	.	C	.	135.82	.	DP=36	GT:AD:DP:RGQ	0/0:36,0:36:99
chr1	97077753	.	T	.	135.82	.	DP=36	GT:AD:DP:RGQ	0/0:36,0:36:99
chr1	97077754	.	T	.	135.82	.	DP=36	GT:AD:DP:RGQ	0/0:36,0:36:99
```

### Input preprocessing

The example workflow for data preprocessing to obtain the required GVCF input file is as follows :

<!-- ![alt text](https://github.com/[username]/[reponame]/blob/[branch]/image.jpg?raw=true) -->
![alt text](https://github.com/NBT-GeTH/pharmvip-guideline/blob/master/resources/samples/vcf_processing.png )

#### 1. Map FASTQ-reads to the GRCh38 reference genome
```shell
bwa mem -K 10000000 \
       -M reference.fasta\
        -R '@RG\\tID:input\\tLB:input\\tSM:input\\tPL:ILLUMINA' \
        $read1 \
        $read2 | samtools view -bS -@ ${task.cpus} -o input.bam
```
#### 2. Mark Duplicates
```shell
java -jar picard.jar MarkDuplicates \
      I=input.bam \
      O=marked_duplicates.bam \
      M=marked_dup_metrics.txt
```
#### 3. Base Recalibration
```shell
gatk BaseRecalibrator \
   -I input.bam \
   -R reference.fasta \
   --known-sites sites_of_variation.vcf \
   --known-sites another/optional/setOfSitesToMask.vcf \
   -O recal_data.table
```
```shell
gatk PrintReads \
	-R reference.fasta \
   	-I input.bam \
	-BQSR recal_data.table \
	-o input.recal.bam
```
```shell
samtools index input.recal.bam input.recal.bam.bai
```    

#### 4. Variant Calling Per-Sample
```shell
gatk --java-options "-Xmx4g" HaplotypeCaller \
-R reference.fasta \
-I input.bam \
-ERC GVCF \
-variant_index_type LINEAR  \
-variant_index_parameter 128000 \
-o input.g.vcf
```

#### 5. Joint-Call Reference
```shell
gatk --java-options "-Xmx4g" GenotypeGVCFs \
-R reference.fasta \
--include-non-variant-sites true \
--allow-old-rms-mapping-quality-annotation-data true \
-V input.g.vcf.gz \
-O input.vcf.gz \
```

#### 6. Consolidate GVCFs
```shell
gatk --java-options "-Xmx4g" CombineGVCFs \
-R reference.fasta \
--variant sample1.g.vcf.gz \
--variant sample2.g.vcf.gz \
-O combineCohort.g.vcf.gz
```

#### 7. Joint-Call Cohort
```shell
gatk --java-options "-Xmx4g" GenotypeGVCFs \
-R reference.fasta \
--include-non-variant-sites true \
--allow-old-rms-mapping-quality-annotation-data true \
-V combineCohort.g.vcf.gz \
-O GenotypeCohort.vcf.gz
```

#### 8. Select 1 sample (GVCF)
```shell
gatk --java-options "-Xmx4g" SelectVariants \
-V GenotypeCohort.vcf.gz \
-sn sample1 \
-O sample1.vcf.gz
```

## Title

### Place 1

Hello, this is some text to fill in this, [here](#place-2), is a link to the second place.

### Place 2

Place one has the fun times of linking here, but I can also link back [here](#place-1).

### Place's 3: other example

Place one has the fun times of linking here, but I can also link back [here](#places-3-other-example).