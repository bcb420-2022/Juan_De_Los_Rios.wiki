 ## Objective

1. Perform differential gene expression  
2. Perform threshold over-representation analysis  
3. Interpret data  
4. Utilize Rmarkdown features to clean up final document  

Time estimated: 10hr; Time taken: 16hr.  
Date started: 07-03-2022; Date completed: 15-03-2022 

 ## Progress

1. Ran code from Assignment 1 to generate normalized counts from our dataset then saved it onto computer for future use
2. Performed research as to how to adjust multiple hypothesis testing method when using edgeR; it's a parameter for the TopTags function
3. Generated MDS graph of data from Assignment 1 to determine if experimental categories already defined by our dataset served as the best model for differential expression analysis
4. Calculated p-values for gene expressions from normalized dataset; had to do research into multiple hypothesis correction methods to accomplish this, although the best one ended up being the default Benjamini-Hochberg procedure.
5. Researched information conveyed by and how create MA plots and Volcano plots. Ultimately chose to create Volcano plot for assignment since it made the best use of the variables already available to us through edgeR topTags function. 
6. Generated heatmap for top hits from differential expression analysis.  
7. Used GProfiler to perform over-representation analysis on thresholded list of genes. Researched how to insert images from computer into Rmarkdown files and collected results from ORA using website's PNG feature.
8. Researched different papers that have discussed the impact of hypoglycaemia on human primary astrocytes to see if any supported results from analysis.
9. Created bib file and set up Rmarkdown document to utilize bibtext feature for citations. Had to research how to generate citations for R packages in .bib files using knitr package.

 ## Result

1. Created RNotebook that takes normalized counts from Assignment 1 and performs a Differential Expression and Over-representation analysis on the dataset.
2. Included interpretation of aforementioned analysis results in notebook.

 ## Conclusion
1. Differential Expression and Over-representation analyses are incredibly varied subjects with a multitude of approaches. No universal method exists that serves as the best fit for each type of analysis, so one must research the different options available to them and tailor them to the data they are analyzing.
