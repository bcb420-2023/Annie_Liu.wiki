# Objective 
* Document my process as I work through assignment 3

Started: Mar 23, 2023

Finished: April 2, 2023

Time Estimated: ~15-20 hours

Time Spent: 13 hours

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

7. Picked the vpu mediated degradation pathway to look into more closely 

8. Created a STRING graph with logFC and Pvalue annotations.

# Results

A brief summary of the results I got:

**Summarize your enrichment results.**
In the AS to all comparison ranked list, the top five annotations were associated with ion homeostasis and mitochondrial translation initiation. 
I find the ion homeostasis factor rather interesting, as I faintly recall regulations of some charged ions being important in the production of mucus 
in the lungs while a symptom of asthma includes over production of mucus. 

I also looked into the AR to all comparison even though not too many genes were significant or passed correction. The top five annotations revolved 
around functions in the central dogma, that being protein folding and mRNA transport. 

**How do these results compare to the results from the thresholded analysis in Assignment #2. Compare qualitatively. Is this a straight forward comparison? Why or why not?**

For the AS comparison in the tresholded analysis, the whole list results were very generally described as "regulation of primary metabolic process" whereas for the non-thresholded gene set analysis there is a lot more granularity with the annotations. This may be a semantic quirk based on how 
specific the databases are, but nonetheless, it's not exactly a one to one comparison. As similar observation is made with the AR comparison as well.


There are 457 nodes and 2076 edges in this map under a moderately conserved threshold of p-value < 0.005 and FDR < 0.075 in the raw Enrichment map.

**Annotate your network - what parameters did you use to annotate the network. If you are using the default parameters make sure to list them as well.**

I used the AutoAnnotate app to cluster nodes together by a pathway. I used the default MCL Cluster algorithm with the label column GS_DESCR and 40 for the max number of annotations in order to make the image a bit more readable.

Innate immune response-associated themes and other immune system related themes were present in this analysis which is to be expected in the analysis of an asthma related gene set. There was quite a large and dense node labeled "vpu mediated degradation" which is a novel theme in comparison to our previous analysis.


# Conclusion

Ran the following to check compilation:

```
docker run --rm -it -v /Users/annie/Documents/2022\ -\ 2023\ Fall\ Winter/BCB420/Annie_Liu/A2:/home/rstudio/projects  --user rstudio risserlin/bcb420-base-image /usr/local/bin/R -e "rmarkdown::render('/home/rstudio/projects/A3_Annie_Liu.Rmd',output_file='/home/rstudio/projects/A3_Annie_Liu.html')" > processing_output_filename 
```

In conclusion with this very last assignment, there are so many methods out there to find gene associations. There is truly a myriad of dimensions through which we can analyze a dataset, and it's incredibly fun. I'm thoroughly impressed of all the methods and tools that have already been developed, and I look forward to seeing what's to come. 

# References
Croteau-Chonka, D. C., Chen, Z., Barnes, K. C., Barraza-Villarreal, A., Celedón, J. C., Gauderman, W. J., Gilliland, F. D., Krishnan, J. A., Liu, A. H., London, S. J., Martinez, F. D., Millstein, J., Naureckas, E. T., Nicolae, D. L., White, S. R., Ober, C., Weiss, S. T., & Raby, B. A. (2018). Gene Coexpression Networks in Whole Blood Implicate Multiple Interrelated Molecular Pathways in Obesity in People with Asthma. Obesity (Silver Spring, Md.), 26(12), 1938–1948. https://doi.org/10.1002/oby.22341

Doncheva, N. T., Morris, J. H., Gorodkin, J., & Jensen, L. J. (2019). Cytoscape StringApp: Network Analysis and Visualization of Proteomics Data. Journal of proteome research, 18(2), 623–632. https://doi.org/10.1021/acs.jproteome.8b00702

Isserlin, R. (2023). Lecture 10 - Recap and GSA. Quercus.
https://q.utoronto.ca/courses/294979/files/24035557?module_item_id=4287874&fd_cookie_set=1

Isserlin, R. (2023). Lecture 11 -Enrichment Map and other Cytoscape Appsother Cytoscape Apps. Quercus. https://q.utoronto.ca/courses/294979/files/24035526?module_item_id=4287888

Isserlin, R. (2023). Lecture 12 -Enrichment Map and other Cytoscape Appsother Cytoscape Apps. Quercus. https://q.utoronto.ca/courses/294979/files/24035559?module_item_id=4287901

Merico, D., Isserlin, R., Stueker, O., Emili, A., & Bader, G. D. (2010). Enrichment map: a network-based method for gene-set enrichment visualization and interpretation. PloS one, 5(11), e13984. https://doi.org/10.1371/journal.pone.0013984

Robinson, M. D., McCarthy, D. J., & Smyth, G. K. (2010). edgeR: a Bioconductor package for differential expression analysis of digital gene expression data. Bioinformatics (Oxford, England), 26(1), 139–140. https://doi.org/10.1093/bioinformatics/btp616

Roffel, M. P., Boudewijn, I. M., van Nijnatten, J. L. L., Faiz, A., Vermeulen, C. J., van Oosterhout, A. J., Affleck, K., Timens, W., Bracke, K. R., Maes, T., Heijink, I. H., Brandsma, C. A., & van den Berge, M. (2022). Identification of asthma-associated microRNAs in bronchial biopsies. The European respiratory journal, 59(3), 2101294. https://doi.org/10.1183/13993003.01294-2021

Seumois, G., Zapardiel-Gonzalo, J., White, B., Singh, D., Schulten, V., Dillon, M., Hinz, D., Broide, D. H., Sette, A., Peters, B., & Vijayanand, P. (2016). Transcriptional Profiling of Th2 Cells Identifies Pathogenic Features Associated with Asthma. Journal of immunology (Baltimore, Md. : 1950), 197(2), 655–664. https://doi.org/10.4049/jimmunol.1600397

Subramanian, A., Tamayo, P., Mootha, V. K., Mukherjee, S., Ebert, B. L., Gillette, M. A., Paulovich, A., Pomeroy, S. L., Golub, T. R., Lander, E. S., & Mesirov, J. P. (2005). Gene set enrichment analysis: a knowledge-based approach for interpreting genome-wide expression profiles. Proceedings of the National Academy of Sciences of the United States of America, 102(43), 15545–15550. https://doi.org/10.1073/pnas.0506580102

Wickham, H. and Francois, R. (2015) dplyr: A Grammar of Data Manipulation. R Package Version 0.4.3.
http://CRAN.R-project.org/package=dplyr

Wickham H, Hester J, Bryan J (2023). readr: Read Rectangular Text Data. https://readr.tidyverse.org, https://github.com/tidyverse/readr.
