## Analyzing the expression matrix filtering

We dedicated efforts to assess the efficiency of the filtering process in retaining genes relevant to the co-expression study. In this analysis, we examined the expression patterns of gene pairs within the four quartiles of the resulting matrix after filtering, selecting six gene pairs per quartile. This process was executed using [this R script](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/analysisCV/CVgenePairVisualization.R).

The expression patterns of the four quartiles in the expression matrix, generated from the Correr2022 dataset, are displayed below. This dataset is particularly interesting due to its inclusion of 12 contrasting genotypes in fiber accumulation, divided into two groups (6 genotypes classified as high biomass and 6 genotypes classified as low biomass).


![](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/correr/AnalysisCV/top20CV/gene_pairs_quartil_1.png)
![](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/correr/AnalysisCV/top20CV/gene_pairs_quartil_2.png)
![](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/correr/AnalysisCV/top20CV/gene_pairs_quartil_3.png)
![](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/correr/AnalysisCV/top20CV/gene_pairs_quartil_4.png)

It is noteworthy that the expression patterns of these gene pairs are sometimes opposite. Furthermore, the filtering process appears to be effective in selecting genes with high expression values, as evidenced by the increase in normalized counts with VST in the fourth quartile.

Additionally, I developed a [Python script](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/analysisCV/classifyTopCV.py) to label gene groups according to their category (protein-coding, non-coding, protein and non-coding, or unknown).

![](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/correr/AnalysisCV/top20CV/Correr2020_top20CV_classified.png)
