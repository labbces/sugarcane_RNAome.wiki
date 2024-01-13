## Why is it necessary?

I quantified the samples from all genotypes for each of the selected papers (as described here: [Calculating the RNA expression for each sample](https://github.com/labbces/sugarcane_RNAome/wiki/Calculating-the-RNA-expression-for-each-sample)).

Calculating the correlation between pairs of genes is a challenging task when dealing with millions of genes. The gene correlation calculation involves combinations of pairs, where the total number of combinations is represented by:

$C(n, 2) = \frac{n \cdot (n-1)}{2}$

The expression matrix I am working with has `14,982,054` genes (or rows), resulting in `112,230,963,538,431` distinct pairs :dizzy_face:

$C(14,982,054, 2) = \frac{14,982,054 \cdot (14,982,054 -1)}{2} = 112,230,963,538,431$

This makes the task of calculating the correlation between all these pairs computationally ~~impossible~~ challenging. Therefore, it was necessary to apply the strategies below to reduce the size of the matrix before the calculation of the correlation between gene pairs.

## Pipeline

I developed the following [pipeline in R](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/hoang/redes_hoang_filters_VST_prcomp_CENA.R) to import the quantification matrix using `tximport` and utilized the file with MMSeqs2 groups (generated here: [Clustering sequences by identity](https://github.com/labbces/sugarcane_RNAome/wiki/Clustering-sequences-by-identity)) as `tx2gene` (specifically for non-coding RNAs).

Next, I employed `DESeq2` to create a `DESeqDataSet (DDS) object` using the following function: 

```R
dds <- DESeqDataSetFromTximport(txi, colData = samples, design = ~ 1)
```

Following that, replicates were collapsed using the `collapseReplicates` function:

```R
ddsColl <- collapseReplicates(dds, dds$sample, dds$run)
```

After this process, from the initial matrix of `14,982,054` genes, I retained `3,207,768` groups of non-coding genes (tx2gene).

## Removing degraded samples

The pipeline for quantifying transcripts against the pan-transcriptome includes a step to remove sequencing adapters, ribosomal RNA (rRNA) sequences, and filter transcripts for quality (Q>20) before quantification.

As we can observe in the metadata tables, [Hoang](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/hoang/infos_hoang_metadata.tsv), [Correr](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/correr/infos_correr_metadata.tsv) and [Perlo](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/perlo/infos_perlo_metadata.tsv), some samples exhibit high abundances of rRNA. Consequently, samples from genotypes that had more than 30% of sequences removed during quality control were excluded.

```R
withoutDegradedSamples_ddsColl <- ddsColl[, ddsColl$X..Trimmed <= 30]
withoutDegradedSamples_ddsColl
```

## Removing rows (genes) with more than 80% zeros

Rows (genes) with more than 80% zeros were removed:

```R
# *** Calculate the proportion of zeros in each row ***
zero_prop <- rowSums(counts(withoutDegradedSamples_ddsColl) == 0) / ncol(counts(withoutDegradedSamples_ddsColl))

# *** Set a threshold of 80% for zeros ***
threshold <- 0.80

# *** Select rows with less than 80% zeros ***
keep <- zero_prop <= threshold
withoutDegradedSamplesAndZeros_ddsColl <- withoutDegradedSamples_ddsColl[keep,]
```

Due to the size of the dataset we are working with, even after removing genes with low expression (80% or more zeros), we still have a substantial number of genes in the expression matrix:

Hoang2017 dataset (739,534 coding and non-coding genes):
```R
withoutDegradedSamplesAndZeros_ddsColl

class: DESeqDataSet 
dim: 739534 15 
```

Correr2020 dataset (1,038,938 coding and non-coding genes):
```R
withoutDegradedSamplesAndZeros_ddsColl

class: DESeqDataSet 
dim: 1038938 12 
```

Pelo2022 dataset (1,382,689 coding and non-coding genes):
```R
withoutDegradedSamplesAndZeros_ddsColl

class: DESeqDataSet 
dim: 1382689 106 
```

## Applying Variance Stabilizing Transformation (VST) on the counts

When analyzing RNA-seq data, two crucial properties to consider are the presence of extreme values and the mean-variance dependency (heteroscedasticity). The use of logarithmic transformation or variance-stabilizing transformation (VST) is common to address these issues. Log and VST methods help mitigate extreme values in the skewed distribution of RNA-seq data.

Heteroscedasticity is observed in RNA-seq data, where genes with higher average expression exhibit larger observed variances across samples, indicating varying expression levels from sample to sample. This phenomenon is visualized through per-gene standard deviation plotted against the rank of average expression.

The figure below plots the standard deviation of the transformed data, across samples, against the mean, using the raw counts, the shifted logarithm transformation (log2(n + 1)) and the variance stabilizing transformation.

![effects_of_transformations_on_variance.png](https://github.com/labbces/sugarcane_RNAome/blob/main/images/effects_of_transformations_on_variance.png)

The shifted logarithm has elevated standard deviation in the lower count range, while for the variance stabilized data the standard deviation is roughly constant along the whole dynamic range.

We chose to apply the variance-stabilizing transformation to the counts after filtering degraded samples, removing zeros, and filtering for low coefficients of covariance, using the following code:

```R
# *** Adding a pseudocount (+1) to counts ***
pseudocount <- 1
dds_counts <- counts(withoutDegradedSamplesAndZeros_ddsColl)
dds_counts_pseudo <- dds_counts + pseudocount

# *** Creating a new DESeqDataSet object with adjusted counts ***
dds_pseudo <- DESeqDataSetFromMatrix(countData = dds_counts_pseudo,
                                     colData = colData(withoutDegradedSamplesAndZeros_ddsColl),
                                     design = ~ 1)

# *** Applying VST to DESeqDataSet object ***
dds_vst <- varianceStabilizingTransformation(dds_pseudo)
```

After that, we decided to focus only on the most highly expressed genes under the analyzed conditions, that is, those with significant coefficients of variation.

## Removing genes with "low" Coefficient of Variation (CV)
 
Initially, we established a cutoff to include only the top 20% of genes with the highest coefficient of variation.

```R
# *** Calculate the Coefficient of Variation (CV) after VST transformation ***
cv_after_vst <- apply(assay(dds_vst), 1, function(x) sd(x) / mean(x))

# *** Add the CV as a new row to ddsColl object ***
rowData(dds_vst)$cv <- cv_after_vst

 *** 7 - Filter genes by top 20% CV

# *** Sort genes indices based on CV ***
sorted_genes <- order(rowData(dds_vst)$cv, decreasing = TRUE)

# *** Calculate the index for the top 20% *** 
top_20_percent_index <- round(length(sorted_genes) * 0.20) #20%

# *** Select the top 20% genes ***
top_20_percent_genes <- rownames(dds_vst)[sorted_genes[1:top_20_percent_index]]

# *** Filter the ddsColl object to keep only the top 20% genes ***
ddsColl_top_20_percent <- dds_vst[top_20_percent_genes, ]
```

After these filters, I ended up with a filtered matrix containing `147,907` coding and non-coding genes for the Hoang2017 dataset:
```R
ddsColl_top_20_percent

class: DESeqDataSet 
dim: 147907 15 
```

This matrix exhibits the following coefficient of variation distribution:
![Hoang2017 CV after filters](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/hoang/largeData6_beautiful_top20cv/QuantificationMatrix_CoefficientVariation_top20CV.png)

Following the same steps for the Correr2020 dataset, [using this script](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/correr/redes_correr_filters_VST_prcomp_CENA.R), this process resulted in a filtered matrix with `207,788` non-coding genes:

```R
ddsColl_top_20_percent

class: DESeqDataSet 
dim: 207788 12 
```

Which presents the following coefficient of variation distribution:
![Correr2020 CV after filters](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/correr/largeData6_beautiful_top20cv/QuantificationMatrix_CoefficientVariation_top20CV.png)

The same was done for the Perlo2022 dataset, [using this script](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/perlo/redes_perlo_filters_VST_prcomp_CENA.R), resulting in `276,538` non-coding genes:

```R
ddsColl_top_20_percent

class: DESeqDataSet 
dim: 276538 63
```

That exhibit the following coefficient of variation distribution:
![Perlo2022 CV after filters](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/perlo/largeData6_beautiful_top20cv/QuantificationMatrix_CoefficientVariation_top20CV.png)

