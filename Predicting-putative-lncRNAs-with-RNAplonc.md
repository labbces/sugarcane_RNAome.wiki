## Predicting non-coding sequences with RNAplonc
* [RNAplonc](https://github.com/TatianneNegri/RNAplonc) is a classifier designed to detect lncRNAs in plants using mRNA-based data. Developed and trained using lncRNA and mRNA data obtained from five plant species (thale cress, cucumber, soybean, western balsam-poplar, and Asian rice), RNAplonc harnesses the power of 16 carefully selected features from a pool of over 5,000 features, employing the REPTree algorithm for robust feature selection.

* Having XXX, along with the lncRNAs previously identified as non-coding by CPC2 in the [preceding step](https://github.com/labbces/sugarcane_RNAome/wiki/Predicting-putative-lncRNAs-with-CPC2), I ran [this script]() to predict lncRNAs with RNAplonc (which runs `a Snakefile XXX`).

* Of the `11,178,089` transcripts classified as non-coding by CPC2, RNAplonc classified `9,894,831 (88.52%)` as long non-coding.

## Extracting RNAplonc non-coding sequences
* Aa