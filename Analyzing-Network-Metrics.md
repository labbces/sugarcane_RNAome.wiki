Node degrees (genes) for each network were calculated [using this script](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/networkMetrics/calculateDegree.py). This measurement is essential for understanding the connectivity within the network, as the degree of a node represents the number of connections it has to other nodes. Highly connected nodes, or hubs, can significantly influence network dynamics and robustness.

The degree distribution was analyzed [using this script](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/networkMetrics/plotNetworkDegree.py), resulting in the following degree distribution. The degree distribution provides insights into the network's topology and helps identify whether the network follows common patterns such as a normal distribution, power-law distribution, or another type.

> Note: Before plotting the degree distribution, it is necessary to sort the genes by their degree. e.g:
> ```bash
> sort -k2,2nr Perlo2022_counts_filters_VST_CNC_CV_above0.6_mcl_degree.tsv > Perlo2022_counts_filters_VST_CNC_CV_above0.6_mcl_degree_sorted.tsv
> ```


Example: Network Perlo CV > 0.6

![](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/perlo/networkMetrics/CV0.6/Perlo2022_counts_filters_VST_CNC_CV_above0.6_mcl_degree_distribution.png)

To further investigate the nature of the network, a scale-free network analysis was performed [using this script](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/networkMetrics/plotPowerLawExpoent.py). Scale-free networks are characterized by a power-law degree distribution, where a few nodes (hubs) have many connections, while most nodes have few connections. This property has been observed in many biological networks and is believed to contribute to their robustness and resilience against random failures.

The resulting distribution on a log-log scale is shown below, which helps to identify if the network exhibits scale-free properties.

Example: Network Perlo CV > 0.6

![](https://github.com/labbces/sugarcane_RNAome/blob/main/scripts/coExpression/fiberAndSugar/perlo/networkMetrics/CV0.6/Perlo2022_counts_filters_VST_CNC_CV_above0.6_mcl_degree_powerLaw_expoent.png)