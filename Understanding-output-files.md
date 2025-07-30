## SCANS output description

For each method, you will have 2 types of output file:
- one detailed by species pair to be analyzed
- one global by species with a summary compared to all other species analyzed

### Method 1
Detailed results for synteny method 1 are saved in `scans_results/method1/syntenyByPair`.
In these files, lncRNA and surrounding PCGs (Protein-Coding Genes) gene_id for query species are associated to their orthologous lncRNA-PCGs in the target species. 
Important additional information:
- strands for orthologous trio PCG-lnc-PCG 
- configuration of lncRNA compared to PCG (`lncRNA_conf`): between, overlapping PCG, contained in PCG
- distance between lncRNA and PCGs
- lncRNA orthology type (`orthology_type`): one_to_one, one_to_many, many_to_one...

<height="600" alt="cov_id_liftoff" src="/path/to/figure" />

Global results for synteny method 1 are saved in `scans_results/method1/mergedSyntenyBySpecies`.
There is one file per query species recapitulating all orthologies determined in all target species:
- lncRNA gene_id of query species
- orthologous lncRNA gene_id in each target species
- lncRNA orthology type between query and target species
- `profilIndication` recapitulates the number of orthology for each query lncRNAs by orthology type (i.e. `one_to_one:2` means that query lncRNA is orthologous to one lncRNA in 2 target species)

<height="600" alt="cov_id_liftoff" src="/path/to/figure" />

### Method 2
Detailed results for synteny method 2 are saved in `scans_results/method2/syntenyByPairFeelnc`.
In these files, lncRNA and its closest PCG gene_id for query species are associated to their orthologous lncRNA-PCG in the target species. 
Important additional information:
- classification of lncRNA compared to PCG (`conf`) determined by FEELnc: lincConv, lincDivg, lncgConv (see [FEELnc classification](./Understanding-how-methods-work.md))
- distance between lncRNA and PCG
- lncRNA orthology type (`orthology_type`): one_to_one, one_to_many, many_to_one...

<height="600" alt="cov_id_liftoff" src="/path/to/figure" />

Global results for synteny method 2 are saved in `scans_results/method1/mergedSyntenyBySpeciesFeelnc`.
There is one file per query species recapitulating all orthologies determined in all target species:
- lncRNA gene_id of query species
- orthologous lncRNA gene_id in each target species
- lncRNA orthology type between query and target species
- `profilIndication` recapitulates the number of orthology for each query lncRNAs by orthology type (i.e. `one_to_one:2` means that query lncRNA is orthologous to one lncRNA in 2 target species)

<height="600" alt="cov_id_liftoff" src="/path/to/figure" />

### Method 3
Detailed results for sequence alignment method 3 are saved in `scans_results/query_species/query_to_target_lncRNA/alignment_analysis/query_to_target_mapped_knownGenes.txt`.
In these files, each lncRNA gene_id has been successfully aligned on known target gene_id (lncRNA or mRNA) 
Important additional information:
- overlapping fraction between aligned sequence and target annotation (bedtools feature)
- gene_biotype of the aligned target feature
- if aligned lncRNAs are in the same or antisense strand (`strand_match`) 
- lncRNA orthology type (`query_gene_classif`): one_to_one, one_to_many, many_to_one...
