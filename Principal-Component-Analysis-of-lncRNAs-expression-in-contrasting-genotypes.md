## Principal Component Analysis (PCA)

The PCA of the coding and non-coding genes from contrasting genotypes was plotted using the following [pipeline in R](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/correr/filterFunctionTopCV/filter_VST_function_top20CV.R).

## Correr2020 - PCA Analysis of contrasting genotypes in fiber and sugar content

Genotypes seem to cluster based on biomass accumulation capacity into high biomass and low biomass groups.

![Correr2020_PCA.png](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/correr/largeData6_beautiful_top20cv/plot_pca_vst_withTissues.png)

The genotypes appear to cluster in the same way in the PCA published by the authors, [available here](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7526157/bin/12864_2020_7091_MOESM1_ESM.pdf):

![Correr2020_Supplementary_Material_PCA.png](https://github.com/labbces/sugarcane_RNAome/blob/main/images/Correr2020_PCA.PNG)

## Perlo2022 - PCA Analysis of contrasting genotypes in fiber and sugar content

Aa

![Perlo2022_PCA.png](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/perlo/largeData6_beautiful_top20cv/plot_pca_vst_withTissues.png)


## Hoang2017 - PCA Analysis of contrasting genotypes in fiber and sugar content

Genotypes do not appear to cluster based on tissue type (internode_type) and sugar content. This phenomenon may be attributed to variability in the quality of the RNA-seq data. These samples seem to be degraded, as evidenced by significant amounts of rRNA in some, as [indicated in this table](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/hoang/infos_hoang_metadata.tsv).

### Sugar content
![Hoang2017_PCA.png](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/hoang/largeData6_beautiful_top20cv/plot_pca_sugar_content_withTissues.png)

### Tissue
![Hoang2017_PCA.png](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/hoang/largeData6_beautiful_top20cv/plot_pca_vst_withTissues.png)