# Evidence specific scores:

## vep_sum	

Sum of consequence impacts of LD SNP across all transcripts of gene:
* 'HIGH': 4,
* 'MEDIUM': 3,
* 'LOW': 2,
* 'MODIFIER': 1,
* 'MODERATE': 1

## vep_mean	

Mean of consequence impacts of LD SNP across all transcripts of gene:
* 'HIGH': 4,
* 'MEDIUM': 3,
* 'LOW': 2,
* 'MODIFIER': 1,
* 'MODERATE': 1

## GTEx__tissue_	

1 - pvalue of association between the LD SNP and the Gene in GTEx for that tissue

## GTEx	

Maximum of all the above GTEx scores

## VEP	

Max of consequence impacts of LD SNP across all transcripts of gene:

* 'HIGH': 4,
* 'MEDIUM': 3,
* 'LOW': 2,
* 'MODIFIER': 1,
* 'MODERATE': 1

## Fantom5	

Maximum score of FANTOM5 link between LD SNP and gene, normalised for FDR

## DHS	

Maximum score of ENCODE DHS link between LD SNP and gene, normalised for FDR

## PCHiC	

Maximum score of CHiCAGO links between LD SNP and gene across tissues, normalised for FDR

## Nearest	

1 if gene has the nearest protein-coding TSS to LD SNP, 0 otherwise

## Regulome	

1 if LD SNP is of Category 1 or 2, 0.5 if LD SNP in Category 3

## GERP	

GERP conservation score across mammalian species

# Overall Score
The `score` value in column 28 of the basic out is the sum of columns:
* Regulome                                                                                                        
* VEP                                                                                                              
* GTEx                                                                                                                     
* Fantom5                                                                                                                  
* DHS                                                                                                                      
* PCHiC                                                                                                                    
* Nearest

