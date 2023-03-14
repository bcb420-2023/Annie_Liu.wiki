# Objective 
* Document my process and procedures on Assignment 2

Started: Feb. 28, 2023

Finished: Mar 14, 2023

Time Estimated: 15 hours

Time Spent: ~ 15 hours

# Procedure
Ran the docker code
`docker run -e PASSWORD=changeit --rm \
  -v /Users/annie/Documents/2022\ -\ 2023\ Fall\ Winter/BCB420/Annie_Liu:/home/rstudio/projects \
  -p 8787:8787 \
  risserlin/bcb420-base-image:latest`

1. Exported my table from the previous assignment as a txt file 
2. Added an introduction to the dataset that I cleaned in the previous assignment 
3. Used circlize and ComplexHeatMap to create a heatmap and used edgeR to create an MDS plot 
4. Used glmQL for fit from the edgeR package and Benjamin-Hochberg for correction 
5. Created a volcano plot for each comparison (AS to all, AR to all)
6. Created a heatmap for the differential expression data
7. Created a thresholded list for each comparison 
8. Ran `gprofiler2::gost` on each threshold list 
9. Visualized the gost outputs 

# Results 
# Conclusion
# References

https://www.nathalievialaneix.eu/doc/html/solution-edgeR-rnaseq.html

Kolberg, L., Raudvere, U., Kuzmin, I., Vilo, J., & Peterson, H. (2020). gprofiler2 -- an R package for gene list functional enrichment analysis and namespace conversion toolset g:Profiler. F1000Research, 9, ELIXIR-709. https://doi.org/10.12688/f1000research.24956.2

Seumois, G., Zapardiel-Gonzalo, J., White, B., Singh, D., Schulten, V., Dillon, M., Hinz, D., Broide, D. H., Sette, A., Peters, B., & Vijayanand, P. (2016). Transcriptional Profiling of Th2 Cells Identifies Pathogenic Features Associated with Asthma. Journal of immunology (Baltimore, Md. : 1950), 197(2), 655–664. https://doi.org/10.4049/jimmunol.1600397

