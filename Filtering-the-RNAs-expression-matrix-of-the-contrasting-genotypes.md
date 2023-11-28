## Why is it necessary?

I quantified the samples from all genotypes for each of the selected papers (as described here: [Calculating the RNA expression for each sample](https://github.com/labbces/sugarcane_RNAome/wiki/Calculating-the-RNA-expression-for-each-sample)).

Calculating the correlation between pairs of genes is a challenging task when dealing with millions of genes. The gene correlation calculation involves combinations of pairs, where the total number of combinations is represented by:
​

$C(n, 2) = \frac{n \cdot (n-1)}{2}$

The expression matrix I am working with has `14,982,054` genes (or rows), resulting in `112,230,963,538,431` distinct pairs :dizzy_face:

$C(14,982,054, 2) = \frac{14,982,054 \cdot (14,982,054 -1)}{2} = 112,230,963,538,431$

This makes the task of calculating the correlation between all these pairs computationally ~~impossible~~ challenging. Therefore, it was necessary to apply the strategies below to reduce the size of the matrix before the calculation of the correlation between gene pairs.

##