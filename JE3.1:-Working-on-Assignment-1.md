# Objective 
* Document my process and procedures on Assignment 1

Started: Jan 27. 2023 

Finished: Feb 21, 2023

Time Estimated: 10 hours

Time Spent: ~20 hours

# Running Docker Code

`
docker run -e PASSWORD=changeit --rm \
  -v /Users/annie/Documents/2022\ -\ 2023\ Fall\ Winter/BCB420/Annie_Liu/A1:/home/rstudio/projects \
  -p 8787:8787 \
  risserlin/bcb420-base-image:latest
`

# Procedure
1. Downloaded the GEOmetadb.sqlite on the R server that's running on docker 
2. Played around with the GEO tools 
3. Picked the dataset GSE75011
4. Read the corresponding paper [Transcriptional Profiling of Th2 Cells Identifies Pathogenic Features Associated with Asthma](https://journals.aai.org/jimmunol/article/197/2/655/105721/Transcriptional-Profiling-of-Th2-Cells-Identifies)
4. Cleaned the dataset by filtering using the cpm function from edgeR
5. Plotted the resulting data with boxplots and a density graph 
6. Plotted the MDS plot on the three testing conditions
7. Calculated dispersion only on the testing conditions 
8. Due to the fact that this dataset contained gene names, the package HGNChelper was used to map gene names to HGNC gene names. This column was added to the data.
9. Using the HGNC, AnnotationDbi and org.HS.eg.db were used to retrieve Ensembl IDs based on HGNC symbols
10. A final table of normalized counts to HUGO symbols and Ensembl was created 
 
# Results 

Ran 
`docker run --rm -it -v /Users/annie/Documents/2022\ -\ 2023\ Fall\ Winter/BCB420/Annie_Liu/A1:/home/rstudio/projects  --user rstudio risserlin/bcb420-base-image /usr/local/bin/R -e "rmarkdown::render('/home/rstudio/projects/A1.Rmd',output_file='/home/rstudio/projects/A1.html')" > processing_output_filename
` to make sure that the notebook could compile.

The final table of normalized counts had 12973 entries with 12161 entries that had both HUGO smybols and Ensembl IDs.
 
# Conclusion
When it comes to analyzing datasets, it seems that I really benefit from spending a lot of careful time with them. In the future, I will allocate even more time to really work on these assignments.

# References
Conversion of gene name to ensembl ID. (n.d.). Biostars.org. Retrieved February 20, 2023, from https://www.biostars.org/p/430015/

Isserlin, R. (2023). Lecture 4 - Data Exploration and Normalization. Quercus.
https://q.utoronto.ca/courses/294979/files/24035536?module_item_id=4287827

Isserlin, R. (2023). Lecture 5 - Data Exploration and Identifier Mapping. 
Quercus.
https://q.utoronto.ca/courses/294979/files/24035540?module_item_id=4287835

Seumois, G., Zapardiel-Gonzalo, J., White, B., Singh, D., Schulten, V., Dillon, M., Hinz, D., Broide, D. H., Sette, A., Peters, B., & Vijayanand, P. (2016). Transcriptional Profiling of Th2 Cells Identifies Pathogenic Features Associated with Asthma. Journal of immunology (Baltimore, Md. : 1950), 197(2), 655–664. https://doi.org/10.4049/jimmunol.1600397
