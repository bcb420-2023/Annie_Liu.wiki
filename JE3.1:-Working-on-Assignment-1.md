# Objective 
* Document my process and procedures on Assignment 1

Started: Jan 27. 2023 

Finished:

Time Estimated: 10 hours

Time Spent: 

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
4. Cleaned the dataset by filtering using the cpm function from edgeR
5. Plotted the resulting data with boxplots and a density graph 
 
# Results 
# Conclusion
# References