- [Objective](#objective)
- [Procedure](#procedure)
- [Result](#result)
- [Conclusion](#conclusion)
- [Reference](#reference)

# Objective 

### Objective:
* Conduct a GSEA preranked analysis on a ranked list comparing mesenchymal and immunoreactive ovarian cancer subtypes.
* Mesenchymal genes have positive scores, while immunoreactive genes have negative scores.
* Use the following parameters for the analysis.

### Duration
Estimated Time: 2 hr <br />
Actual Time:  2 hr

# Procedure
## Set Up 
1. Installed GSEA 
2. Download the ranked [gene list](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk)
3. Download geneset from Bader's lab geneset of symbols containing GOBP all pathways but no IEA [geneset](http://download.baderlab.org/EM_Genesets/March_01_2021/Human/symbol/)

## Analysis 
1. Use "Load data" feature to load ranked gene list and geneset
2. Clicked "Run GSEAPreranked"
3. Selected the geneset that I just loaded
5. Selected "No Collapse"
6. Set the Max size and min size to 200 and 15 respectively, other values I left to default.

# Results
1. Explain the reasons for using each of the above parameters.
Maximum geneset size of 200:

* Reduces false-positive results
* Increases the robustness of the analysis
* Limits the size of gene sets to reduce the chances of detecting false positives

Minimum geneset size of 15:

* Ensures gene sets are biologically meaningful
* Reduces the false-positive rate by excluding gene sets with too few genes

Gene set permutation:

* Creates a null distribution of enrichment scores
* Determines the significance of the observed enrichment score
* Helps to account for random variation and provide a more reliable estimate of significance


2. What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions:
> 2.a. What is its pvalue, ES, NES and FDR associated with it.

> 2.b. How many genes in its leading edge?

> 2.c. What is the top gene associated with this geneset.

**Mesenchymal sub type**

top gene set: HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION

a) 
* p-value: 0.0
* ES: 0.86
* NES: 2.55
* FDR: 0.0

b) # genes in leading-edge: 83

c) top gene associated with the gene set: FBN1

**Immunoreactive subtype**

top gene set: HALLMARK_INTERFERON_ALPHA_RESPONSE

a) 
* pvalue: 0.0
* ES: -0.86
* NES: -2.88
* FDR: 0.0

b) # genes in leading-edge: 57

c) top gene associated with the gene set: PROCR

# Conclusion 
GSEA is a valuable tool for identifying enriched biological pathways and gene sets in a ranked gene list. The analysis parameters and settings should be carefully chosen to ensure accurate results. The maximum and minimum gene set sizes can be adjusted to reduce false positives and increase robustness.

# References
Mesenchymal vs Immunoreactive Rank File  (https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk)

Baderlab Gene Set: Subramanian, A., Tamayo, P., Mootha, V.K., Mukherjee, S., Ebert, B.L., Gillette, M.A., Paulovich, A., Pomeroy, S.L., Golub, T.R., Lander, E.S. and Mesirov, J.P., 2005. Gene set enrichment analysis: a knowledge-based approach for interpreting genome-wide expression profiles. Proceedings of the National Academy of Sciences, 102(43), pp.15545-15550.
