- [Objective](#objective)
- [Procedure](#procedure)
- [Result](#result)
- [Conclusion](#conclusion)
- [Reference](#reference)

# Objective 

### Objective:


### Duration
Estimated Time: 2 hr <br />
Actual Time:  1.5 hr

# Procedure
* Obtained a list of genes from a website and pasted it into a gene analysis tool.
* Selected specific parameters for the analysis and did not choose an option that included predicted annotations.
* Chose the Ensembl ID with the most gene ontology (GO) annotations.
* For genes without GO annotations, selected the top option manually.
* Checked the Detailed Results tab to answer a question and clicked on arrows to view additional columns.
* Adjusted the term size slider to between 5 and 200 to filter the results.

# Results

What is the top term returned in each data source?

* GO bio process: Immune System Process
* Reactome: Immune System
* WikiPathways: TYROBP Causal Network

How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)

T represents the number of genes associated with a specific term in a database.
Q represents the number of genes in your input gene list that are also present in the database.
T∩Q represents the number of genes that are associated with the specific term and also present in your input gene list.

T:
GO bio process: Immune System Process: 2710
Reactome: Immune System: 2049
WikiPathways: TYROBP Causal Network: 60


How many genes from our query are found in the above genesets?

T∩Q:
GO bio process: Immune System Process: 288
Reactome: Immune System: 217
WikiPathways: TYROBP Causal Network: 27

Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

Yes, 
GO bio process: Immune response-regulating signaling pathway
Reactome: Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell
WikiPathways: TYROBP causal network in microglia

Which of the 4 ovarian cancer expression subtypes do you think this list represents?
It is Immunoreactive ovarian cancer. 

In a study by Koshiyama (2017), it was found that high-grade serous carcinoma can be categorized into four gene expression subtypes: mesenchymal, immunoreactive, proliferative, and differentiated, as revealed by The Cancer Genome Atlas (TCGA) project.

Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?

# Conclusion 
G:Profiler is a valuable and interesting tool.


# References
https://biit.cs.ut.ee/gprofiler/gost
Koshiyama, D.B., Barbolina, M.V. & Wei, J.J. Signaling pathways and immune evasion mechanisms in ovarian cancer. Biochimica et Biophysica Acta (BBA) - Reviews on Cancer 1869, 117–128 (2017). doi: 10.1016/j.bbcan.2017.01.003. PMID: 28131898.
