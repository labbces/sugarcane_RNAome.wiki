## Computing Pearson correlation

In this initial version, I employed [this script](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/pearsonCorrelation/LSTrAP/pccAllGenes.py) to compute the Pearson correlation for all gene pairs within the filtered matrix containing genes with the highest coefficient of variation (CV), as outlined in the [process described here](https://github.com/labbces/sugarcane_RNAome/wiki/Filtering-the-RNAs-expression-matrix-by-function).
>Only genes with correlation > 70% were retained.

After computing the Pearson correlation of gene pairs, we proceeded to identify co-expressed gene modules using the Markov Clustering Algorithm (MCL). 
>Clustering was performed with a set of 10 inflation values, as [described here](https://github.com/labbces/sugarcane_RNAome/wiki/Analyzing-MCL-clusterings-(effects-of-Inflation-value))