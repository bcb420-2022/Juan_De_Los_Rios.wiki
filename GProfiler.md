## Objective

1. Run enrichment analysis on given list of genes using specified parameters
2. Answer questions on Quercus about results

Time estimated: 1hr; Time taken: 1hr.  
Date started: 02-03-2022; Date completed: 02-03-2022

 ## Progress
1. Making a small note regarding parameters that needed to be changed. Instructions said to change 'multiple hypothesis testing' but I had to edit the significance threshold instead. I assume these are equivalent terms but I figured it should be noted

 ## Result

**1. What is the top term returned in each data source?**  
GO:MF - signaling receptor activity  
GO:BP - immune system process  
GO:CC - side of membrane  
REAC- immune system  
WP - Allograft rejection  

**2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)**  
GO:MF - 1550  
GO:BP - 2748  
GO:CC - 625  
REAC- 2041  
WP - 88   

**3. How many genes from our query are found in the above genesets?**  
GO:MF - 116  
GO:BP - 287  
GO:CC - 87  
REAC- 218  
WP - 31 

**4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?**  
Changed result such that we got these new top terms:  
GO:MF - immune receptor activity  
GO:BP - antigen processing and presentation  
GO:CC - MHC protein complex  
REAC - Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell  
WP - Allograft rejection  

**5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?**  
Given the number of top terms relating to the immune system, in particular the allograft rejection geneset, this list must represent the immunoreactive subtype.  

**6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?**  
TFEC is associated with the protein binding and positive regulation by the cell in response to stress pathways. 

 ## References  
1. Uku Raudvere, Liis Kolberg, Ivan Kuzmin, Tambet Arak, Priit Adler, Hedi Peterson, Jaak Vilo: g:Profiler: a web server for functional enrichment analysis and conversions of gene lists (2019 update) Nucleic Acids Research 2019; doi:10.1093/nar/gkz369 [PDF]. 
