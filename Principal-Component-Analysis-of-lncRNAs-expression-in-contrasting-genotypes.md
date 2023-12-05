## Análise de componentes principais (PCA)

The PCA of the data from contrasting genotypes was plotted using the following [pipeline in R](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/hoang/redes_hoang_tximport_calcZeros_VST_plotPCA_CENA.R).

## Hoang2017 - PCA Analysis of contrasting genotypes in fiber and sugar content

Genotypes do not appear to cluster based on tissue type (internode_type). This phenomenon may be attributed to variability in the quality of the RNA-seq data. These samples seem to be degraded, as evidenced by significant amounts of rRNA in some, as [indicated in this table](Aa).

![Hoang2017_PCA.png](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/hoang/largeData/plot_pca_vst_withTissues.png)

Upon removal of the degraded samples: Aa

## Correr2020 - PCA Analysis of contrasting genotypes in fiber and sugar content

Genotypes seem to cluster based on biomass accumulation capacity into high biomass and low biomass groups.

![Correr2020_PCA.png](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/correr/largeData/plot_pca_vst_withTissues.png)
