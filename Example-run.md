## Using the command line

### Code:
Rscript main_comut_script.R test_data/shuffled_maf_with_pair_id.maf test_data/shuffled_snv_gene_list.tsv test_data/shuffled_focality_file.tsv test_data/shuffled_cna_gene_list.tsv test_data/shuffled_melted_clinical_response.tsv test_data/shuffled_melted_genomics.tsv test_data/shuffled_pair_order.tsv test_data/shuffled_gene_order.tsv "./"

### Output:
A pdf called "output_pretty_comut_plot.pdf" in the current working directory.

### Notes:
To use the main_comut_script.R in the command line, you must be sure to have all required input parameters, and it does not allow for flexible plotting (i.e. including other genomic features, clinical parameters, etc.). I included this functionality so users can modify the Rscript to their needs and then subsequently use the command line for quick plot creation once it has been configured. 

## Using an IDE (i.e. RStudio) 
