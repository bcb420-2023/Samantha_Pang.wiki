# Objective 

### Objective:
* Perform non-thresholded pathway analysis on the ranked set of genes from Assignment #2
* Summarize and visualize the enrichment results using Cytoscape and the Enrichment map pipeline.
### Duration
Estimated Time: 8 hr <br />
Actual Time: 24 hr 

# Procedure

## Get Ranked Genes

```
# get samples
expSamples <- read.csv("samples.csv", row.names = 1)
expSamples <- read.csv("samples.csv",
                                    header = TRUE,
                                    stringsAsFactors = FALSE,
                                    check.names=FALSE)
head(expSamples)
# get normalized counts 
normalized_counts <- read.csv(file = "normalized_counts.csv", row.names = 1)
# construct model
model_design_pat <- model.matrix(~ expSamples$Diagnosis)
d = DGEList(counts=normalized_counts, group=expSamples$Diagnosis)
# estimate dispersion
d <- estimateDisp(d, model_design_pat)
# calculate normalization factors
d <- calcNormFactors(d)
# fit model to data
fit <- glmQLFit(d, model_design_pat)
# calculate differential expression
qlf <- glmQLFTest(fit)
# Get all the results
qlf_output_hits <- topTags(qlf, 
                           sort.by = "PValue", 
                           n = nrow(normalized_counts))
# Pass threshold of p-value < 0.05?
length(which(qlf_output_hits$table$PValue < 0.05))
# How many genes pass correction?
length(which(qlf_output_hits$table$FDR < 0.05))
ranked_genes <- qlf_output_hits
```

## GSEA Analysis 

1. Downloaded app
2. Downloaded Human DNA gene set from Bader Labs 
3. Ran PreRanked analysis 
4. Summarized results in report 

## Enrichment Map using Cytoscape 

1. Downloaded app
2. Downloaded all needed apps (AutoAnnotate, Legend Creator, ClusterMap2, etc...)
3. Added results from GSEA to make enrichment map
4. Adjusted parameters to make data presentable
5. Created a collapsed map to investigate themes/pathways

## Post Analysis 
1. Downloaded Human Drug list from Bader Labs
2. Overlayed onto enrichment map to see which drugs are closely tied to the pathways 
3. Investigated the drugs to see how it related to my original hypothesis of the article the dataset came from 

# Conclusion 

In conclusion, the enrichment map analysis provides insights into the molecular mechanisms underlying asthma and highlights potential therapeutic targets for further investigation. These findings further investigated and tied existing knowledge on the molecular mechanisms of asthma into a conclusive piece on how this data may lead to the development of more effective treatments for asthma and COVID-19.

# Reference
Ruth Isserlin (2022) BCB420 Lectures
