## Why is it necessary?

I quantified the samples from all genotypes for each of the selected papers (as described here: [Calculating the RNA expression for each sample](https://github.com/labbces/sugarcane_RNAome/wiki/Calculating-the-RNA-expression-for-each-sample)).

Calculating the correlation between pairs of genes is a challenging task when dealing with millions of genes. The gene correlation calculation involves combinations of pairs, where the total number of combinations is represented by:
​

$C(n, 2) = \frac{n \cdot (n-1)}{2}$

The expression matrix I am working with has `14,982,054` genes (or rows), resulting in `112,230,963,538,431` distinct pairs :dizzy_face:

$C(14,982,054, 2) = \frac{14,982,054 \cdot (14,982,054 -1)}{2} = 112,230,963,538,431$

This makes the task of calculating the correlation between all these pairs computationally ~~impossible~~ challenging. Therefore, it was necessary to apply the strategies below to reduce the size of the matrix before the calculation of the correlation between gene pairs.

## Removing genes (rows) with more than 80% zeros

I developed the following [pipeline in R](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/hoang/redes_hoang_tximport_calcZeros_VST_plotPCA_CENA.R) to import the quantification matrix using `tximport` and utilized the file with MMSeqs2 groups (generated here: [Clustering sequences by identity](https://github.com/labbces/sugarcane_RNAome/wiki/Clustering-sequences-by-identity)) as `tx2gene` (specifically for non-coding RNAs).

Next, I employed `DESeq2` to create a `DESeqDataSet (DDS) object` using the following function: 

```R
dds <- DESeqDataSetFromTximport(txi, colData = samples, design = ~ 1)
```

Following that, replicates were collapsed using the `collapseReplicates` function:

```R
ddsColl <- collapseReplicates(dds, dds$sample, dds$run)
```

Then, rows (genes) with more than 80% zeros were removed:

```R
# Calculate the proportion of zeros in each row
zero_prop <- rowSums(counts(ddsColl) == 0) / ncol(counts(ddsColl))

# Set a threshold of 80% for zeros
threshold <- 0.80

# Select rows with less than 80% zeros
keep <- zero_prop <= threshold
keep_ddsColl <- ddsColl[keep,]
```

After this process, from the initial matrix of `14,982,054` genes, I retained `3,207,768` groups of non-coding genes (tx2gene). 
Following the removal of rows with more than 80% zeros, I ended up with a filtered matrix containing only `350,775` non-coding genes for the Hoang2017 dataset.

Following the same steps for the Correr2020 dataset, [using this script](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/correr/redes_correr_tximport_calcZeros_VST_plotPCA_CENA.R), this process resulted in a filtered matrix with only `875,464` non-coding genes.