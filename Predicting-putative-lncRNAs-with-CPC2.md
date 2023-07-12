## Calculating coding potential with CPC2
* [CPC2](http://cpc2.gao-lab.org/) is a fast and accurate coding potential calculator based on sequence intrinsic features. 
* Version: [CPC2 standalone-1.0.1](https://github.com/gao-lab/CPC2_standalone/releases/tag/v1.0.1)
* The first step of getting putative non-coding sequences from sugarcane transcriptomes was executed by [submitCPC2.sh](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/codingPotential/submitCPC2.sh). This script runs CPC2 and generate a `CPC2_output.txt` for every transcriptome.

## Extracting CPC2 non-coding sequences
* `CPC2_output.txt` contains the following features: 

| ID | peptide_length | Fickett_score | isoelectric_point | ORF_integrity | coding_probability | coding_label |
|----|----------------|---------------|-------------------|---------------|--------------------|--------------|
* I wrote a [simple python script](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/extractNonCodingSequences/extractCPC2NonCodingSequences.py) to extract only sequences assigned as `noncoding` by CPC2 (just looking into coding_label column).
* Of the `16,237,098` initial transcripts, CPC2 classified `11,178,089` as non-coding