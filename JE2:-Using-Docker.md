# Objective 
* Create Docker image built from course base docker image 

Started: January 18, 2023  

Finished: January 19, 2023

Time Estimated: 1

Time Spent: 2.5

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

6. Built the image
7. Ran docker run command 
8. Created the R notebook and added in the R code
9. Pushed to the repo

# Results 
I completed all of the task details and now have the bcb420 repo on my computer

# Conclusion
Docker is indeed a powerful tool, but it seems that my computer doesn't like to build images too much. It was really slow at certain points, so I think I need to be more careful with the processes I have running 

# References
https://github.com/Bioconductor/bioconductor_docker#modify
https://docker-curriculum.com/#our-first-image