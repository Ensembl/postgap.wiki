Several criteria are used to assess the correctness of the POSTGAP output (QC), in order to rapidly identify data errors or problems. These are used to check:
* Correct format of data values - e.g. Disease IDs must start with "EFO_".
* Correct type of data values - e.g. <code>string</code>, <code>int</code>, <code>float</code>, <code>boolean</code>
* Correct range of data values, e.g. value must be in the range 0.0 to 1.0 - i.e. [0.0, 1.0]

## POSTGAP 20180209 Data Format
The data format for the latest release of POSTGAP is defined below. The output is a tab-delimited table, with one unique SNP to target assignment per row.

The following table specifies the ranges and values that each field can have.

|ColName|ColIndex|Description|DataType|Range|Values|
|-------|-------:|:----------|:-------|:----|:-----|
ld_snp_rsID|0|SNP being tested|string|.|(rs\|ss)(\d+)|
chrom|1|SNP chromosome in GRCh37 assembly|.|.|1-22, X, Y|
pos|2|SNP position in GRCh37 assembly|int|.|.|	
GRCh38_chrom|3|SNP chromosome in GRCh38 assembly|string|.|.|	
GRCh38_pos|4|.|int|.|.|		
afr_maf|5|MAF|float|[0.0, 1.0]|.|		
amr_maf|6|MAF|float|[0.0, 1.0]|.|		
eas_maf|7|MAF|float|[0.0, 1.0]|.|	
eur_maf|8|MAF|float|[0.0, 1.0]|.|	
sas_maf|9|MAF|float|[0.0, 1.0]|.|	
gene_symbol|10|HGNC Gene Symbol|string|.|.|
gene_id|11|.|string|.|^ENSG\d+$|	
gene_chrom|12|Gene chromosome|string|.|1-22, X, Y|	
gene_tss|13|Gene TSS|.|.|.|	
GRCh38_gene_chrom|14|Gene chromosome in GRCh38 assembly|string|.|1-22, X, Y|	
GRCh38_gene_pos|15|Gene TSS in GRCh38 assembly|.|.|.|	
disease_name|16|.|.|.|.|
disease_efo_id|17|.|.|.|^EFO_\d+$|	
score|18|.|.|[0.0, 1.0]|.|
rank|19|.|.|.|.|	
r2|20|.|.|.|.|	
cluster_id|21|.|.|.|.|
gwas_source|22|.|.|.|.|	
gwas_snp|23|.|.|.|.|	
gwas_pvalue|24|.|.|.|.|	
gwas_pvalue_description|25|.|.|.|.|
gwas_odds_ratio|26|.|.|.|.|
gwas_beta|27|.|.|.|.|
gwas_size|28|.|.|.|.|
gwas_pmid|29|.|.|.|.|
gwas_study|30|.|.|.|.|
gwas_reported_trait|31|.|.|.|.|
ls_snp_is_gwas_snp|32|.|.|.|.|
vep_terms|33|.|.|.|.|
vep_sum|34|.|.|.|.|
vep_mean|35|.|.|.|.|
GTEx|36|.|.|.|.|
VEP|37|.|.|.|.|
Fantom5|38|.|.|.|.|
DHS|39|.|.|.|.|
PCHiC|40|.|.|.|.|
Nearest|41|.|.|.|.|
Regulome|42|.|.|.|.|
VEP_reg|43|.|.|.|.|

## Other constraints
Each line represents a unique SNP to target assignment. The key for each assignment is: LD_SNP___GWAS_SNP___Disease_ID___Gene_ID___PMID

The components of the key are:
* LD_SNP - the SNP which is annotated.
* GWAS_SNP - the GWAS SNP from GWAS Catalog which the LD_SNP is linked to.
* Disease_ID - the disease which the GWAS_SNP is linked to.
* Gene_ID - the gene that the LD_SNP is assigned to
* PMID - the publication that the GWAS_SNP to disease association is published in.



