# Objective 
* Work through the G profiler homework

Started: Mar 6, 2023

Finished: Mar 7, 2023

Time Estimated: 1 hour

Time Spent: 50 minutes

# Procedure
1. Copy and paste the list of genes from the assignment into G:profiler 
2. Followed the parameters as defined in the homework 

# Results 
1. What is the top term returned in each data source?

GO:BP - Immune System Process
Reactome - Immune System
WP - TYROBP Causal network in microglia

2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)

GO:BP - 5142
REAC - 732
WP - 334

3. How many genes from our query are found in the above genesets?

According to the query info, about 456 of our genes are included

4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

That definitely did change the results as the top term name is now different than it previously was.

5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?

According to Verhaak et al. (2013) there are four types of high grade serious ovarian carcinoma: differentiated, immunoreactive, mesenchymal, and proliferative. From a cursory look at the characteristics of ovarian cancer types, I think the list represents immunoreactive ovarian cancer given the prevalence of immune related genes

# Conclusion

There are a large variety of bioinformatic tools hosted online.

# References

Verhaak, R. G., Tamayo, P., Yang, J. Y., Hubbard, D., Zhang, H., Creighton, C. J., Fereday, S., Lawrence, M., Carter, S. L., Mermel, C. H., Kostic, A. D., Etemadmoghadam, D., Saksena, G., Cibulskis, K., Duraisamy, S., Levanon, K., Sougnez, C., Tsherniak, A., Gomez, S., Onofrio, R., … Cancer Genome Atlas Research Network (2013). Prognostically relevant gene signatures of high-grade serous ovarian carcinoma. The Journal of clinical investigation, 123(1), 517–525. https://doi.org/10.1172/JCI65833