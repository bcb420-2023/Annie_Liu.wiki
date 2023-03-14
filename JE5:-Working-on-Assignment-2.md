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

![image](https://user-images.githubusercontent.com/56055607/225112335-87090b18-757b-4deb-9d61-a47cb223f01e.png)

**Calculate p-values for each of the genes in your expression set. How many genes were significantly differentially expressed? What thresholds did you use and why?**

In our comparison of AS to all, there were 1934 genes with p-values less than 0.05. In our comparison of AR to all, there were 1179 genes with p-values less than 0.05.

**Multiple hypothesis testing - correct your p-values using a multiple hypothesis correction method. Which method did you use? And Why? How many genes passed correction?**

I used Benjamin-Hochberg as a multiple hypothesis correction method because this is what the original publishers of the dataset used. In our comparison of AS to all, 435 genes that passed correction. In our comparison of AR to all, 17 genes passed correction. 

**Show the amount of differentially expressed genes using an MA Plot or a Volcano plot. Highlight genes of interest.**

See the section "Volcano Plot of Differentially Expressed Genes"

**Visualize your top hits using a heatmap. Do you conditions cluster together? Explain why or why not.**

See the section "Heatmap of Top Hits" for the graphs. What is striking to me is that in both the AR to All comparison and AS to All comparison, the HC (control) group clearly clusters together which implies that the differential expression in the AR and AS group is more similar to each other than to the HC group. This supports the notion that AS and AR have similar pathologies as stated in the original paper. 

**Which method did you choose and why?**

I chose gprofiler because I found its interface intuitive and easy to use in our homework assignment. In addition, gprofiler also updates its data regularly and has a very straightforward R package. Both of these factors made it a no brainer for this assignment. 

**What annotation data did you use and why? What version of the annotation are you using?**

I used GO:BP for gene ontology as this data source is updated very regularly. I used Wikipathways as I was interested in biological pathway analysis, and I like that Wikipathways is an open sourced project with a lot of available data that is not vetted by a certain group (Bohler et al. 2016). 

Versions:

[1] "annotations: BioMart\nclasses: releases/2022-12-04"
[1] "20221210"



**How many genesets were returned with what thresholds?**

We used a P value of <0.05 as is convention. The genesets returned are as follows: 

2970 genes were returned in our full list AS to all comparison.
1489 genes were returned in our full list AR to all comparison.
595 genes were returned in our upregulated list AS to all comparison.
2644 genes were returned in our downregulated list AS to all comparison.
465 genes were returned in our upregulated AR to all comparison.
1050 genes were returned in our downregulated AR to all comparison.



**Run the analysis using the up-regulated set of genes, and the down-regulated set of genes separately. How do these results compare to using the whole list (i.e all differentially expressed genes together vs. the up-regulated and down regulated differentially expressed genes separately)?**

We will look at the GEO:BP results as every list had hits in GEO:BP but not all had hits in WP.

Since in the AS to other groups comparison, there were no significant results in the upregulated list, but quite a number of significant results in the downregulated list, thus the whole list results reflect this distinction.


In contrast to the AS to all group, the AR to all group did not have signficant hits in the upregulated and downregulated graphs as shown above. Thus, the term results for the query including the entire gene list is not identical to either the upregulated gene list result or downregulated gene list result.

**Do the over-representation results support conclusions or mechanism discussed in the original paper?**

The over-representation results differ from the conclusions and mechanisms discussed in the original paper. 
The original paper highlighted Il17RB, MAN1A1, CASP2 among other genes of interest whole the top genes in my results include HMGB2, ODC1, H1-10 and so forth. 

It is relevant to note that the original paper used weighted gene coexpression network analysis which is a method of finding correlated genes which would have likely contributed differing gene lists. They also used the DESeq2 package for their analysis while I used edgeR and these packages are based on similar but different hypotheses.


**Can you find evidence, i.e. publications, to support some of the results that you see. How does this evidence support your results.**

The top gene that this analysis found was HMGB2 which, according to its Uniprot profile (https://www.uniprot.org/uniprotkb/P26583/entry), is a gene
involved in immune responses; however, there does not appear to be a publication currently linking it to asthma or allergic rhinitis.




# Conclusion

Ran the following to check compilation:

```
docker run --rm -it -v /Users/annie/Documents/2022\ -\ 2023\ Fall\ Winter/BCB420/Annie_Liu/A2:/home/rstudio/projects  --user rstudio risserlin/bcb420-base-image /usr/local/bin/R -e "rmarkdown::render('/home/rstudio/projects/A2_Annie_Liu.Rmd',output_file='/home/rstudio/projects/A2_Annie_Liu.html')" > processing_output_filename 
```
# References


Bohler, A., Wu, G., Kutmon, M., Pradhana, L. A., Coort, S. L., Hanspers, K., Haw, R., Pico, A. R., & Evelo, C. T. (2016). Reactome from a WikiPathways Perspective. PLoS computational biology, 12(5), e1004941. https://doi.org/10.1371/journal.pcbi.1004941

Isserlin, R. (2023). Lecture 6 - Differential Expression. Quercus.
https://q.utoronto.ca/courses/294979/files/24035541?module_item_id=4287845

Isserlin, R. (2023). Lecture 7 -Annotation Dataset and Intro to Pathway analysis. Quercus. https://q.utoronto.ca/courses/294979/files/24035553?module_item_id=4287856

Kolberg, L., Raudvere, U., Kuzmin, I., Vilo, J., & Peterson, H. (2020). gprofiler2 -- an R package for gene list functional enrichment analysis and namespace conversion toolset g:Profiler. F1000Research, 9, ELIXIR-709. https://doi.org/10.12688/f1000research.24956.2

Langfelder, P., & Horvath, S. (2008). WGCNA: an R package for weighted correlation network analysis. BMC bioinformatics, 9, 559. https://doi.org/10.1186/1471-2105-9-559

Gu, Z., Gu, L., Eils, R., Schlesner, M., & Brors, B. (2014). circlize Implements and enhances circular visualization in R. Bioinformatics (Oxford, England), 30(19), 2811–2812. https://doi.org/10.1093/bioinformatics/btu393

Moisan, A., Gonzales, I., & Villa-Vialaneix, N. (2014, December 10). Practical statistical analysis of RNA-Seq data - edgeR. Retrieved March 14, 2023, from Nathalievialaneix.eu website: https://www.nathalievialaneix.eu/doc/html/solution-edgeR-rnaseq.html

Raudvere, U., Kolberg, L., Kuzmin, I., Arak, T., Adler, P., Peterson, H. and Vilo, J., 2019. g: Profiler: a web server for functional enrichment analysis and conversions of gene lists (2019 update). Nucleic Acids Research, 47(W1), pp.W191-W198.; doi:10.1093/nar/gkz369

Robinson, M. D., McCarthy, D. J., & Smyth, G. K. (2010). edgeR: a Bioconductor package for differential expression analysis of digital gene expression data. Bioinformatics (Oxford, England), 26(1), 139–140. https://doi.org/10.1093/bioinformatics/btp616

Seumois, G., Zapardiel-Gonzalo, J., White, B., Singh, D., Schulten, V., Dillon, M., Hinz, D., Broide, D. H., Sette, A., Peters, B., & Vijayanand, P. (2016). Transcriptional Profiling of Th2 Cells Identifies Pathogenic Features Associated with Asthma. Journal of immunology (Baltimore, Md. : 1950), 197(2), 655–664. https://doi.org/10.4049/jimmunol.1600397

UniProt Consortium (2023). UniProt: the Universal Protein Knowledgebase in 2023. Nucleic acids research, 51(D1), D523–D531. https://doi.org/10.1093/nar/gkac1052

Zuguang Gu, Roland Eils, Matthias Schlesner, Complex heatmaps reveal patterns and correlations in multidimensional genomic data, Bioinformatics, Volume 32, Issue 18, September 2016, Pages 2847–2849, https://doi.org/10.1093/bioinformatics/btw313


