## Principal Component Analysis (PCA)

The PCA of the coding and non-coding genes from contrasting genotypes was plotted using the following [pipeline in R](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/correr/filterExpressionMatrix/filter_expression_matrix_apply_VST.R).

## Correr2020 - PCA Analysis of contrasting genotypes in fiber and sugar content

Genotypes are clustered based on biomass accumulation (high biomass and low biomass groups).

<p float="left">

  <img src="https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/correr/filterExpressionMatrix/Correr2020_CNC_VST_PCA_withTissues.png" width="500" />

  <img src="https://github.com/labbces/sugarcane_RNAome/blob/main/images/Correr2020_PCA.PNG" width="550" />

</p>

The genotypes in the left PCA are clustered in the same way as in the PCA published by the authors (right), [available here](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7526157/bin/12864_2020_7091_MOESM1_ESM.pdf)

>**Note**: Only protein-coding RNAs were quantified and analyzed in the authors' PCA, whereas in the present study, I am analyzing the entire composition of RNAs (non-coding and coding). The percentage explained by components 1 and 2 for the PCA of the entire set of RNAs is low compared to the PCA of coding RNAs, one explanation for this could be the high variability of non-coding RNAs not specific to the conditions presented

## Perlo2022 - PCA Analysis of contrasting genotypes in fiber and sugar content

The internodes from different collections are separated by the clusters.

<p float="left">

  <img src="https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/perlo/filterExpressionMatrix/Perlo2022_CNC_VST_PCA_withTissues.png" width="500" />

  <img src="https://github.com/labbces/sugarcane_RNAome/blob/main/images/Perlo2022_PCA.PNG" width="460" />

</p>

The clusters appear similar to the PCA clustering published by the authors (right), [available here](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9110458/figure/Fig1/)
>**Note**: We observed an overlap in the two PCAs for internodes 8 from collections 1 and 2, and internodes Ex-5.

## Hoang2017 - PCA Analysis of contrasting genotypes in fiber and sugar content

Genotypes do not appear to cluster based on sugar content (left) and tissue type (right). 

<p float="left">

  <img src="https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/hoang/filterExpressionMatrix/Hoang2017_CNC_VST_PCA_withTissues.png" width="500" />

  <img src="https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/hoang/filterExpressionMatrix/Hoang2017_CNC_VST_PCA_withTissues.png" width="500" />

</p>

This phenomenon may be attributed to variability in the quality of the RNA-seq data. These samples seem to be degraded, as evidenced by significant amounts of rRNA in some, as [indicated in this table](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/hoang/infos_hoang_metadata.tsv).