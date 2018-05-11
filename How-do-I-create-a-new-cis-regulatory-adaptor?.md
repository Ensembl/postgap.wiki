In `lib/postgap/Cisreg.py` add an adaptor object at the second to last line, following the model below:

```
class My_New_Cisreg_Adaptor(Cisreg_source):
	display_name = "My new source of cis-regulatory data"

	
	def run (self, snps, tissues):
		"""
			Returns all genes associated to a set of SNPs in DHS
			Args:
			* [ SNP ]
			* [ string ] (tissues)
			Returntype: [ Regulatory_Evidence ]
		"""
		# Connect to DB, filter...
		return [Cisregulatory_Evidence(
			snp = SNP(rsID=XXX, chrom=XXX, pos=XXX), # (string, string, int) 
			gene = Gene(name=XXX, id=XXX, chrom=XXX, tss=XXX, biotype=XXX), # (string, string ENSG\d+, string, int, string), or use postgap.Ensembl_lookup.get_ensembl_gene(ensembl_ID) 
			score = XXX, # float
			source = self.display_name,
			study = XXX, # String or None
			tissue = XXX, # String or None
			info = XXX # Hash or None
 		)] # This is a list, you can have as many as you like
```