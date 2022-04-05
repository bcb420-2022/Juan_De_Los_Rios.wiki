 ## Objective

1. Perform non-thresholded geneset enrichment analysis
2. Visualize geneset enrichment in Cytoscape 
3. Investigate ATF4 activation of ER stress genes pathway in more detail using WikiPathways
4. Interpret data    

Time estimated: 10hr; Time taken: 10hr.  
Date started: 28-03-2022; Date completed: 04-04-2022 

 ## Progress

1. Investigated how to designate Assignemnt 3 RNotebook as a 'child' of Assignment 2 RNotebook using link provided by instructor (https://yihui.org/knitr/demo/child/)
2. Used data from Assignment 2 to generate ranked gene list for GSEA Preranked analysis; already understood how to do so through GSEA homework.
3. Investigated how to summarize results of Preranked analysis using kable-generated tables. Decided on showing top 10 hits for overexpressed and underexpressed enriched pathways.
4. Installed EnrichmentMap, yFiles Layout Algorithms and WikiPathways apps from Cytoscape app menu. 
5. Generated enrichment map from GSEA Preranked results. Used "Style' function in Cytoscape to modify annotation so that node size corresponded FDR q-value rather than geneset size. 
6. Utilized yFiles organic layout as basis for restructuring enrichment map followed by Circular layout for difficult to interpret clusters of nodes.
7. Utilized grouping and collapse functions in Cytoscape to reduce groups of nodes to their most important unifying pathway, reducing redundancy in our network.
8. Imported 'ATF4 activates gene in response to endoplasmic reticulum stress - Homo sapiens' network from WikiPathways and annotated color of each gene to depend on their respective rank by importing gene ranked list. 
9. Researched function of noteworthy genes in aforementioned pathway in order to better understand impact of hypoglycaemia on it; ATF4 is a transcription factor associated with the response to glucose deprivation, while HERPUD1 is a gene associated with the unfolded protein response.

 ## Result

1. Created RNotebook that performs enrichment analysis using ranked gene list generated from previous assignment and records visualization of results from Cytoscape
2. Included interpretation of aforementioned analysis results in notebook.

 ## Conclusion
1. In addition to having learned about an alternative method for analyzing pathway enrichment, I now recognize the importance of being able to visualize those results through Cytoscape. Having the option to arrange and collapse a network for ease of interpretation, and possessing the ability to utilize apps like WikiPathways to explore certain pathways in more detail, allows for a much more comprehensive understanding of the gene expression in our dataset.
