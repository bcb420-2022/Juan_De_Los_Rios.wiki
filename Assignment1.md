 ## Objective

1. Find and select an expression data set that abides by assignment rules
2. Clean data and map it to HUGO symbols
3. Apply normalization
4. Interpret and document data

Time estimated: 10hr; Time taken: 24hr+.  
Date started: 01-02-2022; Date completed: 13-02-2022 

 ## Progress

1. Used Docker to run BCB420 image and accessed it on localhost:8787
2. Removed time limit on downloads to be able to retrieve GEOmetadb.sqlite   
  `options(timeout = 0)`
3. Downloaded GEOmetadb.sqlite file and searched GEO for dataset that matched specifications of the assignment.   
  `con <- DBI::dbConnect(RSQLite::SQLite(), 'GEOmetadb.sqlite')`
4. Experimented on downloaded dataset with code from lecture, a process which ended largely in failure due to the dataset coming in a different data format than that from the lecture
5. Converted downloaded data into a data frame to ease future data manipulation
6. Utilized edgeR package to filter out statistically insignificant results from dataset.   
  `cpms = edgeR::cpm(testing_frame[, 2:21])`           
  `keep = rowSums(cpms > 1) >= 5`         
7. Researched HUGO symbols to confirm genes were properly labeled in downloade dataset
8. Researched assigned papers on normalization methods to decide which one to utilize for downloaded dataset. Ultimately decided on TMM method.
9. Utilized RNotebook functions to Knit code into an HTML file
10. Looked into further methods to optimize transfer of dataset into data frame since it currently takes roughly half an hour. Best method would have been to filter data prior to transfer, but I was not able to find a way to subset the data in the format it came in.

 ## Result

1. Created RNotebook that downloads supplementary files from desired GSE, then filters, cleans, and normalizes data from those files. 
2. Created HTML link to Notebook: https://github.com/bcb420-2022/Juan_De_Los_Rios/blob/main/assignment1DeLosRios.html

 ## Conclusion

Manipulating data we receive and ensuring that it meets certain standards of quality allows us to make future analysis that much more impactful by removing statistically insignificant data and misleading variation caused by biological and mechanical functions.