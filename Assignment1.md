 ## Objective

1. Find and select an expression data set that abides by assignment rules
2. Clean data and map it to HUGO symbols
3. Apply normalization
4. Interpret and document data

Time estimated: 10hr; Time taken: .  
Date started: 01-02-2022; Date completed: 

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

 ## Result



 ## Conclusion

