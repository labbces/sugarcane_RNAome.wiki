Similar to how we can ease the visualization of module expression with heatmaps, it's also feasible to visualize the functional enrichment of proteins present in a co-expression module. I've developed a [script to conduct a functional enrichment analysis](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/moduleAnnotation/Correr/CNC/enrichmentGO.R) of each co-expression module. This approach uses the Fisher's exact test, employing the topGO library for each module with co-expressed coding and non-coding genes.

## Correr 2020 - Module 16
![](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/moduleAnnotation/Correr/CNC/results/module_16_GO_30Terms_Fisher.png)

This module is enriched with proteins involved in protein regulation and protein transport.

>It's important to note that this analysis is conducted only for protein-coding genes that have an assigned GO term.
>
>GO annotation for protein sequences was performed using PANNZER2 (which utilizes the SANSparallel server to search for homologous proteins in the Uniprot database).