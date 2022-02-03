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


 ## Result



 ## Conclusion

