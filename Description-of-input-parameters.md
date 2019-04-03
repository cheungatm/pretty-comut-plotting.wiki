## Parameters

--maf_with_pair_id = a maf file that must include column names: 'pair_id', 'Hugo_Symbol', 'Variant_Classification', and 'Protein_Change' as called by your standard variant calling pipeline/method (Mutect, etc.).

pair_id | Hugo_Symbol | Variant_Classification | Protein_Change
------------ | ------------ | ------------ | ------------
sample1 | TP53 | Missense_Mutation | p.C135W


--snv_gene_list = .tsv file of desired genes (taken from SNVs in the maf) to include in the plot that must include column name: 'Hugo_Symbol'

| Hugo_Symbol |
-------------- |
TP53 |


--cna_focality_file = .tsv file of copy number events that must include column names: 'pair_id', 'Hugo_Symbol', 'chr', 'start', 'end', and 'segment_CN_interpretation' (based on whatever CNA calling method you prefer).


pair_id | Hugo_Symbol | chr | start | end | segment_CN_interpretation
------------ | ------------ | ------------ | ------------ | ------------ | ------------
sample1 | TP53 | 17 | 7565097 | 7590856 | Loss of heterozygosity


--cna_gene_list = .tsv file of desired genes (taken from CNAs in the cna_focality_file) to include in the plot that must include column name: 'Hugo_Symbol'.


| Hugo_Symbol |
-------------- |
TP53 |


--melted_clinical_response_df = .tsv file of melted (i.e. long-form) clinical data that must include column names: 'pair_id', 'variable', and 'value' (ex. 'sample_1' 'response_type' 'exceptional')


pair_id | variable | value | 
------------ | ------------ | ------------ |
sample1 | response | exceptional |
sample2 | response | non-responder |


--melted_genomics_df = .tsv file of melted (i.e. long-form) genomics data that must include column names: 'pair_id', 'variable', and 'value'.

*note: the two "melted" files can be the same file, but this example just happens to split clinical from the more meta genomic data. 

pair_id | variable | value | 
------------ | ------------ | ------------ |
sample1 | tumor_mutational_burden | 4.3 |
sample1 | sample_purity | 0.62

--pair_order_list = .tsv file of desired order of the columns (left to right) that must include column name: 'pair_id'


| pair_id |
-------------- |
sample1 |
sample2 |


--gene_order_list = .tsv file of desired order of the genes (top to bottom) that must include column name: 'Hugo_Symbol'.
(NOTE: genes included in here from cna_gene_list must have '\_cna' appended to the end to specify you want to plot the CNA corresponding to that gene and not the SNV.

| Hugo_Symbol |
-------------- |
TP53 |
SPOP |
TP53_cna |
