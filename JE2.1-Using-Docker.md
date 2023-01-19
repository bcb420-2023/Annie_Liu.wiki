# Objective 
* Create Docker image built from course base docker image 

Started: January. 18, 2023  

Finished:

Time Estimated: 1

Time Spent: 

# Procedure
1. Cloned my repo to local 
2. docker pulled the base image onto my local folder 
3. Read through `[Bioconductor Readme on packages and using Docker containers](https://github.com/Bioconductor/bioconductor_docker#modify)`
4. `touch Dockerfile` in the folder for Docker assignment
5. Added 
`
FROM risserlin/bcb420-base-image
RUN R -e 'BiocManager::install("DESeq2")'
RUN R -e "install.packages('pheatmap',dependencies=TRUE, repos='http://cran.rstudio.com/')"`

# Results 
# Conclusion
# References