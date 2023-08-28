## Annotation of ncRNAs families

We employed [Infernal](http://eddylab.org/infernal/) in combination with the [Rfam database](https://rfam.org/) to predict and annotate ncRNA families.

Rfam is a comprehensive database that encompasses multiple sequence alignments, consensus secondary structures, and covariance models (CMs) representing various classes of ncRNAs, including microRNAs, small nuclear RNAs (snRNAs), ribosomal RNAs (rRNAs), transfer RNAs (tRNAs), and other functional RNA molecules. These families are curated and classified based on experimental evidence and computational predictions.

Infernal utilizes `Rfam's CM database` to search for potential ncRNA family members within a given transcriptomic sequence. By scanning the input sequence using the CMs, Infernal detects regions that exhibit sequence and structural similarities to known ncRNAs. This approach enables us to identify and characterize potential ncRNA candidates present in the `11,178,089` [putative lncRNAs previously identified by CPC2](https://github.com/labbces/sugarcane_RNAome/wiki/Predicting-putative-lncRNAs-with-CPC2).

I have developed a [Snakemake pipeline](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/runInfernal/Snakefile) to automate the execution of the annotation of ncRNAs with Infernal/Rfam approach. This pipeline requires the `cmscan` tool from Infernal and both `Rfam.cm` and `Rfam.clanin` from the Rfam database. In this preliminary result, the pipeline was used to run Infernal's `cmscan` on all putative ncRNAs identified by CPC2 in each of the 48 transcriptomes.

**Note:** The `Z-score` calculated for the putative ncRNA consensus is `12.423724`.
```bash
#Determine the total database size for the genome you are annotating.

../../../Infernal/bin/esl-seqstat putative_ncRNA_consensus.fa

Format:              FASTA
Alphabet type:       DNA
Number of sequences: 8392174
Total # residues:    6211862334
Smallest:            301
Largest:             16294
Average length:      740.2

#cmscan Z score:

(6.211.862.334*2)/1.000.000 = 12.423724
```

**Note:** To speed up the execution of Infernal, I splitted the putative ncRNA consensus input file into 1000 parts before the execution of the `Snakemake pipeline`. This split was performed using [this fasta-splitter](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/runInfernal/fasta-splitter.pl) by the following code:

```bash
./fasta-splitter.pl --n-parts 1000 --out-dir ./../data/ --line-length --nopad putative_ncRNA_consensus.fa
```

**Note:** The Snakefile pipeline also requires the following files: `genotypes.csv` and `parts.csv`. The `genotypes.csv` file contains the names of the genotypes separated by commas, in this case, `genotype=putative_ncRNA_consensus`, while `parts.csv` contains the quantity of parts into which the genotypes are divided to accelerate the pipeline execution (1-1000). To generate the `parts.csv` file, use the provided code below:

```bash
echo $(seq -s',' 1 1000) > parts.csv
```

[This script](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/runInfernal/infernal_brain.sh) was used to run the automated pipeline using Snakemake for the annotation of ncRNAs families with the Infernal/Rfam approach. At the end of this pipeline, the files `cmscan.tblout` and `cmscan.out` were generated for each part of the putative ncRNA consensus file.

## Plotting results

I have developed [this Python script](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/runInfernal/plotGraph/plot_heatmap_infernal_ncrnas.py) to plot the heatmap of ncRNAs annotated by Infernal/Rfam. To run this script, you need to make the following modifications based on the tblout output files:

```bash
# Concatenate all parts identified by Rfam
for i in `ls -1 *.tblout`; do cat $i >> putative_ncRNA_consensus.complete.cmscan.tblout; done

# Converting into a readable format
cat putative_ncRNA_consensus.complete.cmscan.tblout | grep -v "#" | awk 'NR{printf "%s\t%s\t%s\t%s\t%s\t%s\t%s\t%s\t%s\t%s\n" ,$1,$2,$3,$4,$6,$10,$11,$12,$18,$20}' >> putative_ncRNA_consensus.complete.formated.cmscan.tblout

# Extracting results for each genotype
#OBS: "samples_batch.txt" is a file with the names of all 48 genotypes, one per line
for i in `cat samples_batch.txt`;do grep $i putative_ncRNA_consensus.complete.formated.cmscan.tblout >> ${i}.complete.rfam.cmscan.tblout; done

# Generate file to plot graph of ncRNAs (running countRfamClass.py)
for i in `cat samples_batch.txt`; do ./countRfamClass.py ${i}.complete.rfam.cmscan.tblout >> ${i}.RfamClassesCount; done

# Add suffix to input file to plot graph
echo "genotype,snoRNA,tRNA,miRNA,intron groups (I and II),spliceosomal RNA,TPP,enod40" >> heatmap_infernal_48_rfam_cpcncrnas.csv

ls *RfamClasses*
B1.RfamClassesCount         GT96-167.RfamClassesCount     KQB08-32953.RfamClassesCount  QA96-1749.RfamClassesCount     ROC20.RfamClassesCount
B2.RfamClassesCount         GUC10.RfamClassesCount        KQB09-20432.RfamClassesCount  QBYN04-26041.RfamClassesCount  ROC22.RfamClassesCount
Co06022.RfamClassesCount    GUC2.RfamClassesCount         KQB09-20620.RfamClassesCount  QC02-402.RfamClassesCount      ROC26.RfamClassesCount
Co8021.RfamClassesCount     GXU-34140.RfamClassesCount    KQB09-23137.RfamClassesCount  QN05-1460.RfamClassesCount     SP80-3280.RfamClassesCount
CoV92102.RfamClassesCount   GXU-34176.RfamClassesCount    LCP85-384.RfamClassesCount    QN05-1509.RfamClassesCount     T1.RfamClassesCount
CP74-2005.RfamClassesCount  KQ08-2850.RfamClassesCount    MS6847.RfamClassesCount       QN05-1743.RfamClassesCount     T2.RfamClassesCount
F1-Bulk-1.RfamClassesCount  KQB07-23863.RfamClassesCount  MT11-610.RfamClassesCount     QN05-803.RfamClassesCount      TUC717.RfamClassesCount
F1-Bulk-2.RfamClassesCount  KQB07-23990.RfamClassesCount  Q200.RfamClassesCount         QS99-2014.RfamClassesCount     US851008.RfamClassesCount
FN95-1702.RfamClassesCount  KQB07-24619.RfamClassesCount  Q241.RfamClassesCount         RB72454.RfamClassesCount
GN18.RfamClassesCount       KQB07-24739.RfamClassesCount  QA02-1009.RfamClassesCount    RB855156.RfamClassesCount

cat *RfamClasses* >> heatmap_infernal_48_rfam_cpcncrnas.csv
```

After making these modifications, we obtain a file in the following format (csv):

genotype | snoRNA | tRNA | miRNA | intron groups (I and II) | spliceosomal RNA | TPP | enod40
-- | -- | -- | -- | -- | -- | -- | --
B1 | 959 | 28 | 180 | 9 | 16 | 1 | 14
B2 | 885 | 29 | 267 | 9 | 10 | 0 | 8
Co06022 | 797 | 103 | 308 | 11 | 17 | 0 | 3
Co8021 | 635 | 101 | 290 | 18 | 29 | 0 | 9

[This file](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/runInfernal/plotGraph/ncRNA_consensus/heatmap_infernal_48_rfam_cpcncrnas.csv) was used as input to plot the heatmap displaying the distribution of ncRNA families identified by Infernal/Rfam:

![infernal_cpclncrnas_families_48_normalized_annotation.png](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/runInfernal/plotGraph/ncRNA_consensus/infernal_cpclncrnas_families_48_normalized_annotation.png)
