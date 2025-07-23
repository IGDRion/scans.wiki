## SCANS output description

- info that can be found in detailed/merged files for each method
- info that can be found in global final result on all methods (when script added)

## Synteny Methods explanation

Synteny methods are based on scripts developped by Fabien Degalez ([Cross-species orthology detection of long non-coding RNAs (lncRNA) through 13 species using genomic and functional annotations. Degalez et al., 2024. bioRchiv](https://www.biorxiv.org/content/10.1101/2024.10.03.616473v1.full)).

The figure below is extracted from the paper and represents each synteny method:
- method 1 with 2 orthologous Protein Coding Genes (PCGs) as anchors surrounding lncRNA
- method 2 with one closest orthologous PCG as anchor with the same lncRNA classification according FEELnc classification ([FEELnc_classifier.pl](https://github.com/tderrien/FEELnc))

<img width="737" height="526" alt="methods_fabien_agro" src="https://github.com/user-attachments/assets/dc6ca42d-7dc2-42db-937e-bd4974c85e49" />

FEELnc classifier is initially performed on isoforms. The script `FEELnc_tpLevel2gnLevelClassification.R` developped by Degalez et al. allows to obtain lncRNA classification at gene level, as explained here:

<img width="800" alt="SupFigure_2_FEELncClassificationAdapted" src="https://github.com/user-attachments/assets/6c5b54b4-0747-44a8-a990-0318012dd9bd" />

**Legend**

This classification is found in detailed output: `scans_results/method2/syntenyByPairFeelnc/shortNameSP1-shortNameSP2_lncConfigurationHomologyAggregated.tsv`

- lncg = long genic non coding gene with lnc/PCG distance inferior to intergenic/genic threshold 
- linc = long intergenic non coding gene with lnc/PCG distance superior to intergenic/genic threshold
- SS.up/.dw = same strand up/down
- Conv => lnc and PCG are on different strands and convergent
- Divg => lnc and PCG are on different strands and divergent


## Sequence Alignment Method 3 filters
