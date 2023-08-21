## Genotype selection

We selected the following 32 genotypes contrasting in fiber and sugar content to assess co-expression of lncRNAs:

| Paper                | PMID     | Genotype    | SRA Accession                                  |
|----------------------|----------|-------------|-----------------------------------------------|
| Hoang et al. 2017   | [28532419](https://pubmed.ncbi.nlm.nih.gov/28532419/) | Q200        | SRR5258946,SRR5258947,SRR5258986,SRR5258987   |
|                      |          | Q241        | SRR5258948,SRR5258949,SRR5258988,SRR5258989   |
|                      |          | QA96-1749   | SRR5258950,SRR5258951,SRR5258990,SRR5258991   |
|                      |          | QS99-2014   | SRR5258952,SRR5258953,SRR5258992,SRR5258993   |
|                      |          | QN05-1509   | SRR5258954,SRR5258955,SRR5258994,SRR5258995   |
|                      |          | QN05-1743   | SRR5258956,SRR5258957,SRR5258996,SRR5258997   |
|                      |          | QN05-1460   | SRR5258958,SRR5258959,SRR5258998,SRR5258999   |
|                      |          | KQB09-20432 | SRR5258960,SRR5258961,SRR5259000,SRR5259001   |
|                      |          | QA02-1009   | SRR5258962,SRR5258963,SRR5259002,SRR5259003   |
|                      |          | KQB09-20620 | SRR5258964,SRR5258965,SRR5259004,SRR5259005   |
|                      |          | KQB09-23137 | SRR5258966,SRR5258967,SRR5259006,SRR5259007   |
|                      |          | QBYN04-26041| SRR5258968,SRR5258969,SRR5259008,SRR5259009   |
|                      |          | KQB07-24739 | SRR5258970,SRR5258971,SRR5259010,SRR5259011   |
|                      |          | KQB07-24619 | SRR5258972,SRR5258973,SRR5259012,SRR5259013   |
|                      |          | KQ08-2850   | SRR5258974,SRR5258975,SRR5259014,SRR5259015   |
|                      |          | KQB07-23990 | SRR5258976,SRR5258977,SRR5259016,SRR5259017   |
|                      |          | KQB08-32953 | SRR5258978,SRR5258979,SRR5259018,SRR5259019   |
|                      |          | KQB07-23863 | SRR5258980,SRR5258981,SRR5259020,SRR5259021   |
|                      |          | QN05-803   | SRR5258982,SRR5258983,SRR5259022,SRR5259023   |
|                      |          | QC02-402   | SRR5258984,SRR5258985,SRR5259024,SRR5259025   |
| Correr et al. 2020   | [32993494](https://pubmed.ncbi.nlm.nih.gov/32993494/) | Criolla Rayada | ERR4165208,ERR4165232                       |
|                      |          | White Transparent | ERR4165201,ERR4165202,ERR4165203,ERR4165225,ERR4165226,ERR4165227 |
|                      |          | RB72454    | ERR4165198,ERR4165199,ERR4165200,ERR4165222,ERR4165223,ERR4165224 |
|                      |          | RB855156   | ERR4165197,ERR4165221                        |
|                      |          | SP80-3280  | ERR4165204,ERR4165205,ERR4165206,ERR4165228,ERR4165229,ERR4165230 |
|                      |          | TUC71–7    | ERR4165207,ERR4165231                        |
|                      |          | US85–1008  | ERR4165194,ERR4165195,ERR4165196,ERR4165218,ERR4165219,ERR4165220 |
|                      |          | SES205A    | ERR4165190,ERR4165191,ERR4165192,ERR4165214,ERR4165215,ERR4165216 |
|                      |          | Krakatau   | ERR4165189,ERR4165213                        |
|                      |          | IN84-88   | ERR4165193,ERR4165217                        |
|                      |          | IN84-58   | ERR4165185,ERR4165186,ERR4165187,ERR4165209,ERR4165210,ERR4165211 |
|                      |          | IJ76-318  | ERR4165188,ERR4165212                        |

## Generating the RNA expression matrix for every genotype

I developed a [Snakemake pipeline](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/runSalmon/Snakefile) to automate the process of generating an RNA-Seq expression matrix from raw RNA-Seq datasets. The Snakemake pipeline was executed with [this bash script](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/runSalmon/Snakefile.sh).

The following `directed acyclic graph` (DAG) represents the complete automated pipeline using Snakemake to obtain the RNA expression matrix for a genotype (e.g. SP80-3280).

![runSalmon_SnakefileDAG](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/runSalmon/runSalmon_SnakefileDAG.svg)

**download_fastq:** Downloads raw RNA-Seq datasets (fastq.gz) of read 1 and read 2 of the samples.

**bbduk:** Removes adapters, ribosomal RNA (rRNA) sequences, and filters by quality.

**count_raw_sequences:** Counts the number of sequences in raw files, then removes these files.

**salmon_index:** Generates a Salmon index for quantification.

**salmon_quant:** Performs quantification of reads against the Salmon index.

**count_trimmed_sequences:** Counts the number of sequences in trimmed files, then removes these files.

**filter_stranded:** Filters stranded and paired reads after quantification.

**filter_low_mapping_reads:** Filters reads by mapping rate and low percentage of mapped reads.

**preliminar_report:** Generates a preliminary report with statistics of quantified reads.

**merge_quantification_results:** Generates the expression matrix using Salmon quantmerge.

Important: This description document provides an overview of the pipeline. Please refer to the Snakefile and the config.yaml configuration file for complete details on implementation and parameters used in each rule. To run the pipeline, make sure to have a properly configured [config.yaml](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/runSalmon/config.yaml) configuration file. To utilize my bash script to execute the pipeline, you must ensure that the `config.yaml` file is present in your directory, along with the `$genotype_samples.csv`, (e.g. [Q200_samples.csv](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/runSalmon/Q200_samples.csv) file. This latter file contains the SRA/ERR access identifiers for the raw data associated with each genotype. Notably, the Snakefile inherently identifies the genotype's name by extracting it from the `$genotype_samples.csv` file.

## Generating the lncRNAs expression matrix for the contrasting genotypes

Aa