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

4. Downloaded Enrichment Map from the Cytoscape app store https://apps.cytoscape.org/apps/enrichmentmap#:~:text=This%20App%20is%20part%20of,Enrichment%20Analysis%20(GSEA)%20results.


# Results 
# Conclusion
# References

Merico, D., Isserlin, R., Stueker, O., Emili, A., & Bader, G. D. (2010). Enrichment map: a network-based method for gene-set enrichment visualization and interpretation. PloS one, 5(11), e13984. https://doi.org/10.1371/journal.pone.0013984
Robinson, M. D., McCarthy, D. J., & Smyth, G. K. (2010). edgeR: a Bioconductor package for differential expression analysis of digital gene expression data. Bioinformatics (Oxford, England), 26(1), 139–140. https://doi.org/10.1093/bioinformatics/btp616

Seumois, G., Zapardiel-Gonzalo, J., White, B., Singh, D., Schulten, V., Dillon, M., Hinz, D., Broide, D. H., Sette, A., Peters, B., & Vijayanand, P. (2016). Transcriptional Profiling of Th2 Cells Identifies Pathogenic Features Associated with Asthma. Journal of immunology (Baltimore, Md. : 1950), 197(2), 655–664. https://doi.org/10.4049/jimmunol.1600397
