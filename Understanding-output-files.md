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

<img width="1235" height="211" alt="method1_detailed" src="https://github.com/user-attachments/assets/21064a49-0c39-4743-84d7-fbc4728cf9b4" />

Global results for synteny method 1 are saved in `scans_results/method1/mergedSyntenyBySpecies`.
There is one file per query species recapitulating all orthologies determined in all target species:
- lncRNA gene_id of query species
- orthologous lncRNA gene_id in each target species
- lncRNA orthology type between query and target species
- `profilIndication` recapitulates the number of orthology for each query lncRNAs by orthology type (i.e. `one_to_one:2` means that query lncRNA is orthologous to one lncRNA in 2 target species)

<img width="840" height="119" alt="method1_global" src="https://github.com/user-attachments/assets/dfecfe62-27a5-46c8-bb04-1a17c2a1f101" />

### Method 2
Detailed results for synteny method 2 are saved in `scans_results/method2/syntenyByPairFeelnc`.
In these files, lncRNA and its closest PCG gene_id for query species are associated to their orthologous lncRNA-PCG in the target species. 
Important additional information:
- classification of lncRNA compared to PCG (`conf`) determined by FEELnc: lincConv, lincDivg, lncgConv (see [FEELnc classification](https://github.com/IGDRion/scans/wiki/Understanding-how-methods-work#synteny-methods))
- distance between lncRNA and PCG
- lncRNA orthology type (`orthology_type`): one_to_one, one_to_many, many_to_one...

<img width="1161" height="196" alt="method2_detailed" src="https://github.com/user-attachments/assets/a5aa448c-919b-40b5-ba60-de165e4b5e17" />

Global results for synteny method 2 are saved in `scans_results/method1/mergedSyntenyBySpeciesFeelnc`.
There is one file per query species recapitulating all orthologies determined in all target species:
- lncRNA gene_id of query species
- orthologous lncRNA gene_id in each target species
- lncRNA orthology type between query and target species
- `profilIndication` recapitulates the number of orthology for each query lncRNAs by orthology type (i.e. `one_to_one:2` means that query lncRNA is orthologous to one lncRNA in 2 target species)

<img width="780" height="104" alt="method2_global" src="https://github.com/user-attachments/assets/d0f2e544-9e0e-44e1-a58a-42bf992fd33e" />

### Method 3
Detailed results for sequence alignment method 3 are saved in `scans_results/query_species/query_to_target_lncRNA/alignment_analysis/query_to_target_mapped_knownGenes.txt`.
In these files, each lncRNA gene_id has been successfully aligned on known target gene_id (lncRNA or mRNA) 
Important additional information:
- overlapping fraction between aligned sequence and target annotation (bedtools feature)
- gene_biotype of the aligned target feature
- if aligned lncRNAs are in the same or antisense strand (`strand_match`) 
- lncRNA orthology type (`query_gene_classif`): one_to_one, one_to_many, many_to_one...

<img width="1153" height="181" alt="method3_detailed" src="https://github.com/user-attachments/assets/f7534f93-37b8-4cd6-a5ed-e9a1bca085f3" />

Global results for synteny method 3 are saved in `scans_results/method3/mergedseqAlignBySpecies`.
There is one file per query species recapitulating all orthologies determined in all target species:
- lncRNA gene_id of query species
- orthologous gene_id (lncRNA or mRNA) in each target species
- lncRNA orthology type between query and target species
- `profilIndication` recapitulates the number of orthology for each query lncRNAs by orthology type
- `biotypeIndication` recapitulates the biotype of all orthologous target genes (i.e. `lncRNA:1,mRNA:1` means that query lncRNA is orthologous to one lncRNA in one target species and to one mRNA in one another target species)

<img width="968" height="132" alt="Capture d’écran 2025-08-05 à 16 47 18" src="https://github.com/user-attachments/assets/42c861d9-94cf-4117-8124-f7f3081a2922" />

### Additional analysis

The module `process_output_results.sh --summary` allows to process all output files obtained with the 3 methods of SCANS to obtain one summary file for the selected species on the 3 methods with a class code to help to identify potentially more conserved lncRNAs.

Detailed results are saved in `scans_results/results_summary/summaryByPair/species_shortName/query_to_target_globalResults.tsv`.

For each lncRNA from selected species, results summary obtained for each pair:
- M1/M2_lncRNA.species = lncRNA gene_id orthologs
- M1/M2_lnc_PCG_(max_)distance.species = distance between lncRNA and PCG for each species (for M1, max distance between left/righ PCG and lncRNA)
- M1/M2/M3_orthology.query.target = orthology type between orthologous lncRNA of query and target species
- M1_orientation.query.target = orientation of orthologous trio PCG-lnc-PCG
    - same: identical orientation for the entire trio
    - reverse: reverse orientation for the entire trio
    - discordant: if one orthologous pcg/lnc has reverse orientation but not the other
- M2_FEELnc_class.query = lncRNA classification obtained by FEELnc compared to its closest PCG
    - lncg = genic
    - linc = intergenic
    - SS.up = lnc upstream compared to PCG
    - SS.dw = lnc downstream compared to PCG
    - Conv = lnc convergent compared to PCG
    - Divg = lnc divergent compared to PCG
- M3_frac_overlap_max.species =	max fraction overlap of transcript sequence alignment obtained by gene with liftoff tool
- M3_geneID.target = gene_id of target orthologous gene obtained by sequence alignment
- M3_biotype.target	= biotype of target orthologous gene (mRNA, lncRNA or both)
- M3_strand_match.query.target = sequence alignment orientation (same_strand or antisense)
- lnc_class.query.target = lnc class corresponding to methods validating lnc conservation
    - 0: no orthology
    - 1: ortholog gene validated by only one method (M1|M2|M3)
    - 2: ortholog gene validated by both synteny methods (M1 & M2)
    - 3: ortholog gene validated by synteny method 2 and sequence alignment (M2 & M3)
    - 4: ortholog gene validated by synteny method 1 and sequence alignment (M1 & M3)
    - 5: ortholog gene validated by the 3 methods (M1 & M2 & M3)
- lnc_corresp.query.target = lncRNA gene_id correspondance between methods if class 2 to 5


Global results for selected species is saved in `scans_results/results_summary/query_species_conservation.tsv`.

For each lncRNA from selected species, results summary obtained for all pair together:
- M1 = synteny method 1 (2 anchors-based)
- M2 = synteny method 2 (1 anchor-based)
- M3 = sequence alignment method (based on liftoff)
- nbTotalSpecies = number of species having the lnc conserved
- orthology = type of orthology + number of species by orthology category for each lncRNA
- species = target species name having the lncRNA conserved
- M3_biotype = target gene biotype (lncRNA, mRNA or both) + number of species by biotype
- allMethods_lncClass = lnc class corresponding to methods validating lncRNA conservation + number of species by class
    - class 0: no orthology
    - class 1: ortholog gene validated by only one method (M1|M2|M3)
    - class 2: ortholog gene validated by both synteny methods (M1 & M2)
    - class 3: ortholog gene validated by synteny method 2 and sequence alignment (M2 & M3)
    - class 4: ortholog gene validated by synteny method 1 and sequence alignment (M1 & M3)
    - class 5: ortholog gene validated by the 3 methods (M1 & M2 & M3)
- allMethods_lncCorresp = lncRNA gene_id correspondance between methods if class 2 to 5 (annotated as `same_lncRNA` if at least one gene_id corresponds in case of many-to-* or *-to-many categories)
