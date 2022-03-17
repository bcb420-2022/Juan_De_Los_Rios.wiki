## Objective

1. Run enrichment analysis on given list of genes using specified parameters
2. Answer questions on Quercus about results

Time estimated: 1hr; Time taken: 1hr.  
Date started: 16-03-2022; Date completed: 16-03-2022

 ## Progress
1. Installed and experimented with GSEA Preranked parameters; to access the 'Basic fields', the application must be in fullscreen
2. Used lecture code to download March 2022 data from baderlab genesets

 ## Result

**1. Explain the reason for using each of the following parameters.**  
Maximum Geneset Size: 200 & Minimum Geneset Size: 15 - Filtering out genesets that are too large and too small helps focus the results of our analysis on more specific, informative genesets. After all, finding that our differentially expressed genes match with 100 genes in a geneset containing thousands is not nearly as noteworthy as finding that they match with 100 genes found in a geneset containing only 150.  

**2. What are the top genesets returned for each subtype?**  
Mesenchymal: Epithelial-mesenchymal transition
Immunoreactive: Interferon Alpha Response

**3. What are the pvalue, ES, NES and FDR associated with each geneset? How many genes are in its leading edge? What is the top gene associated with each geneset?**  
Epithelial-mesenchymal Transition:  
pvalue: 0  
ES: 0.86  
NES: 2.55  
FDR: 0  
Leading edge: 56% of tags  
Top gene: FBN1

Interferon Alpha Response:  
pvalue: 0  
ES: -0.86  
NES: -2.9  
FDR: 0  
Leading edge: 74% of tags  
Top gene: GBP4