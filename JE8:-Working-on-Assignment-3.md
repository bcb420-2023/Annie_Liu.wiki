# Objective 
* Document my process as I work through assignment 3

Started: Mar 23, 2023

Finished: 

Time Estimated: ~15-20 hours

Time Spent: 

# Procedure

1. Ran docker code

`docker run -e PASSWORD=changeit --rm \
  -v /Users/annie/Documents/2022\ -\ 2023\ Fall\ Winter/BCB420/Annie_Liu:/home/rstudio/projects \
  -p 8787:8787 \
  risserlin/bcb420-base-image:latest`

2. Exported the rank gene lists from A2. Turns out there is a specific format that the ranked gene list needs to follow or else it just straight up isn't parsed correctly into the GSEA GUI program. I had to make sure that the sep='/t' in the write table function 

3. Ran ranked gene list in GSEA gui 

4. Downloaded Enrichment Map from the Cytoscape app store https://apps.cytoscape.org/apps/enrichmentmap#:~:text=This%20App%20is%20part%20of,Enrichment%20Analysis%20(GSEA)%20results. Also downloaded cytoscape.

5. Loaded AS_to_ALL with FDR q cutoff of 0.005 and a p-value cutoff of 0.075 while running the enrichment map. These values are considered 
moderately conservative according to the EM documentation https://enrichmentmap.readthedocs.io/en/latest/Parameters.html#parameters. I picked these values as a starting point.

6. Annotated with the Cytoscape app Autoannotate. Created a summary network from the clustered graph.

7. Picked the ion zinc homeostasis pathway to look into more closely 

# Results 
# Conclusion
# References

Croteau-Chonka, D. C., Chen, Z., Barnes, K. C., Barraza-Villarreal, A., Celedón, J. C., Gauderman, W. J., Gilliland, F. D., Krishnan, J. A., Liu, A. H., London, S. J., Martinez, F. D., Millstein, J., Naureckas, E. T., Nicolae, D. L., White, S. R., Ober, C., Weiss, S. T., & Raby, B. A. (2018). Gene Coexpression Networks in Whole Blood Implicate Multiple Interrelated Molecular Pathways in Obesity in People with Asthma. Obesity (Silver Spring, Md.), 26(12), 1938–1948. https://doi.org/10.1002/oby.22341

Merico, D., Isserlin, R., Stueker, O., Emili, A., & Bader, G. D. (2010). Enrichment map: a network-based method for gene-set enrichment visualization and interpretation. PloS one, 5(11), e13984. https://doi.org/10.1371/journal.pone.0013984

Robinson, M. D., McCarthy, D. J., & Smyth, G. K. (2010). edgeR: a Bioconductor package for differential expression analysis of digital gene expression data. Bioinformatics (Oxford, England), 26(1), 139–140. https://doi.org/10.1093/bioinformatics/btp616

Roffel, M. P., Boudewijn, I. M., van Nijnatten, J. L. L., Faiz, A., Vermeulen, C. J., van Oosterhout, A. J., Affleck, K., Timens, W., Bracke, K. R., Maes, T., Heijink, I. H., Brandsma, C. A., & van den Berge, M. (2022). Identification of asthma-associated microRNAs in bronchial biopsies. The European respiratory journal, 59(3), 2101294. https://doi.org/10.1183/13993003.01294-2021

Seumois, G., Zapardiel-Gonzalo, J., White, B., Singh, D., Schulten, V., Dillon, M., Hinz, D., Broide, D. H., Sette, A., Peters, B., & Vijayanand, P. (2016). Transcriptional Profiling of Th2 Cells Identifies Pathogenic Features Associated with Asthma. Journal of immunology (Baltimore, Md. : 1950), 197(2), 655–664. https://doi.org/10.4049/jimmunol.1600397

Subramanian, A., Tamayo, P., Mootha, V. K., Mukherjee, S., Ebert, B. L., Gillette, M. A., Paulovich, A., Pomeroy, S. L., Golub, T. R., Lander, E. S., & Mesirov, J. P. (2005). Gene set enrichment analysis: a knowledge-based approach for interpreting genome-wide expression profiles. Proceedings of the National Academy of Sciences of the United States of America, 102(43), 15545–15550. https://doi.org/10.1073/pnas.0506580102

Wickham, H. and Francois, R. (2015) dplyr: A Grammar of Data Manipulation. R Package Version 0.4.3.
http://CRAN.R-project.org/package=dplyr

Wickham H, Hester J, Bryan J (2023). readr: Read Rectangular Text Data. https://readr.tidyverse.org, https://github.com/tidyverse/readr.
