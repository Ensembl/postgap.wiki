# 1. Extracting significant GWAS peaks

If provided a diseases description(s), it attempts to map it to the [Experimental Factor Ontology (EFO)](https://www.ebi.ac.uk/efo/) using EMBL-EBI's [Zooma service](https://www.ebi.ac.uk/spot/zooma/).

It then uses whatever diseases descriptions and ontology terms available and queries a number of public GWAS databases, in particular:
* [GWAS Catalog](http://www.ebi.ac.uk/gwas/)
* [GRASP](https://grasp.nhlbi.nih.gov/Overview.aspx)
* [GWAS DB](http://jjwanglab.org/gwasdb)
* [Phewas Catalog](https://phewascatalog.org/)

All SNPs with a p-value association below 1e-5 are retained as GWAS SNPs.

# 2. Computing SNP clusters of interest

Using the [1000 Genomes genotypes](http://www.internationalgenome.org/) it creates a cluster around each GWAS SNP, by selecting all SNPs with LD r^2 > 0.7. 

# 3. Extracting regulatory information

It queries a few databases for any evidence of regulatory activity on all of the SNPs:
* [Ensembl](https://www.ensembl.org) for [ExAC](http://exac.broadinstitute.org/) variant frequencies
* [Regulome DB](http://www.regulomedb.org/) for evidence of epigenomic activity

# 4. Extracting cis-regulatory information

It queries a few databases for any evidence of cis-regulatory interactions on all of the SNPs:
* [GTEx](https://gtexportal.org/home/) eQTLs
* [VEP](https://www.ensembl.org/info/docs/tools/vep/index.html) for transcript overlaps
* [Fantom5](http://fantom.gsc.riken.jp/5/) for CAGE-tag activity correlation
* [ENCODE](https://www.nature.com/articles/nature11232) for DNAse Hypersensitivity Correlation
* [CHiCAGO](http://www.cell.com/cell/abstract/S0092-8674(16)31322-8) for Promoter Capture Hi-C links

# 5. Synthesising results

For each relevant (Gene, SNP) pair:

* The *v2g_score* for that (Gene, SNP) pair is the sum of the above scores.

* The *gene_score* for that (Gene, SNP) pair is the v2g_score multiplied by the LD r2 between that SNP and the most significant nearby GWAS SNP.

* The *PICS* score for that SNP is (TODO)

* The *total score* for that (Gene, SNP) pair is:

((f(gene_score) + f(PICS)) / 2)^3

where f is an ad hoc weighting function:

f(X) = X * X^(1/3)