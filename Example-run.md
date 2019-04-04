## Using the command line

### Code:
Rscript main_comut_script.R test_data/shuffled_maf_with_pair_id.maf test_data/shuffled_snv_gene_list.tsv test_data/shuffled_focality_file.tsv test_data/shuffled_cna_gene_list.tsv test_data/shuffled_melted_clinical_response.tsv test_data/shuffled_melted_genomics.tsv test_data/shuffled_pair_order.tsv test_data/shuffled_gene_order.tsv "./"

### Output:
A pdf called "output_pretty_comut_plot.pdf" in the current working directory.

### Notes:
To use the main_comut_script.R in the command line, you must be sure to have all required input parameters, and it does not allow for flexible plotting (i.e. including other genomic features, clinical parameters, etc.). I included this functionality so users can modify the Rscript to their needs and then subsequently use the command line for quick plot creation once it has been configured. 

## Using an IDE (i.e. RStudio)
Most edits for customization can be done in main_comut_script.R (i.e. include fewer clinical parameters, include more genomic features) without needing the helper functions in /scripts subdirectory. 

Load the required libraries and initiate the helper functions located in the /scripts subdirectory.
![load libraries](https://github.com/cheungatm/pretty-comut-plotting/blob/master/images/load_libraries_and_source_fxns.png)

Load in files from local file path (default is to test data included in this repo)
![load_files](https://github.com/cheungatm/pretty-comut-plotting/blob/master/images/load_files.png)

Builds each sub-plot using the helper functions and save as ggplot object
![build_subplots](https://github.com/cheungatm/pretty-comut-plotting/blob/master/images/build_subplots.png)
example of the clinical response subplot:
![clinical subplot](https://github.com/cheungatm/pretty-comut-plotting/blob/master/images/clinical_sub_plot.png)

Aggregate the subplots using the "egg" library.
![create_agg_plot](https://github.com/cheungatm/pretty-comut-plotting/blob/master/images/create_aggregate_comut_plot.png)

Final output:
![pretty_comut](https://github.com/cheungatm/pretty-comut-plotting/blob/master/images/example_comut_plot.png)