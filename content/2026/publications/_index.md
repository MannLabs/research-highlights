---
title: MannLabs @2026
description: The Year 2026 in Review
toc: true
---

In 2026 the lab added new tools for sensitive, scalable and multimodal proteomics. HIP-MS is an ultra-high-throughput affinity-enrichment platform for interactome profiling, and in situ polymerized monolith tips make sample preparation reproducible and format-flexible, with a focus on biofluids. With SCIEX, we also advanced scanning DIA on the new ZenoTOF 8600 system, which records a precursor dimension for every fragment at tenfold higher ion flux. A new spatial proteogenomics workflow measures genome and proteome from the same cells, and matched single-cell proteome and transcriptome data show that the proteome defines cellular state while the transcriptome marks transitions. On the software side, AlphaPeptTools brings MS-based proteomics analysis into the scverse ecosystem, QuantSelect improves fragment-ion selection for quantification, and FastaLake builds compact search databases from de novo peptide evidence. Our Nature Methods Perspective sets out how AI is moving proteomics from protein identification toward virtual cells. These advances build the foundational platforms for future technological advances biological insights in the lab.



### Proteomics Methods

**HIP-MS: An ultra-high-throughput, sensitive, and versatile affinity enrichment platform for static and dynamic interactome profiling.** Grauvogel L, Zollbrecht E, Heymann T, ..., Mann M. *bioRxiv 2026.06.03.729763* ([DOI](https://doi.org/10.64898/2026.06.03.729763)). Affinity enrichment platform for profiling static and dynamic protein interactomes.&#32;

**In situ polymerized monolith tips for reproducible, format-flexible proteomic sample preparation applied to biofluids.** Korff K, Henneberg L, Oliinyk D, ..., Mann M, Müller-Reif JB. *bioRxiv 2026.06.11.731522* ([DOI](https://doi.org/10.64898/2026.06.11.731522)). Monolith-based tips for reproducible sample preparation, applied to biofluids.&#32;

**Scanning DIA on the ZenoTOF 8600 system records a precursor dimension for every fragment at tenfold higher ion flux.** Heymann T, Oliinyk D, Henneberg L, ..., Castro-Perez J, Mann M. *bioRxiv 2026.03.12.711261* ([DOI](https://doi.org/10.64898/2026.03.12.711261)). Developed with SCIEX on its compact ZenoTOF 8600 system, scanning quadrupole DIA (ZT Scan DIA) outperforms conventional variable-window DIA in identifications and quantitative reproducibility, across applications from single cells to post-translational modifications. \[VERIFY: summary from the first version’s abstract; the title changed in version 2.\]

**Cell-type-resolved spatial proteogenomics from matched genome and proteome of the same cells.** Zwiebel M, Wahle M, Stadler R, ..., Nordmann TM, Mann M. *bioRxiv 2026.07.09.737478* ([DOI](https://doi.org/10.64898/2026.07.09.737478)). Spatial workflow measuring genome and proteome from the same cells.&#32;

**In the same cell, the proteome defines cellular state and the transcriptome marks transitions.** Thielert M, Ugur E, Zwiebel M, ..., Mann M. *bioRxiv 2026.08.25.746940* ([DOI](https://doi.org/10.64898/2026.08.25.746940)). Matched single-cell proteome and transcriptome measurements.

### Bioinformatics and Software

**Tree-based quantification infers proteoform regulation in bottom-up proteomics data.** Ammar C, Thielert M, Weiss CAM, ..., Zeng W-F, Mann M. *bioRxiv 2025.03.06.641844* ([DOI](https://doi.org/10.1101/2025.03.06.641844)); provisionally accepted in Nature Biotechnology. AlphaQuant organizes quantitative proteomics data into a hierarchical tree from fragments to genes, recovering up to 50-fold more regulated proteins than a state-of-the-art approach and identifying regulated proteoforms directly from bottom-up data. \[VERIFY: lab is happy to state the provisional acceptance publicly.\] \[IF PUBLISHED before the page goes live: count it as a 9th paper (seventh research article) in the intro and the Publication Summary, and change the Nature Biotechnology row to 2.\]

**AlphaPeptTools: scverse-native analysis of mass spectrometry-based proteomics.** Brennsteiner V, Diedrich L, Ben-Moshe S, ..., Theis FJ, Mann M. *bioRxiv 2026.09.11.750886* ([DOI](https://doi.org/10.64898/2026.09.11.750886)). Analysis toolkit that makes MS-based proteomics data natively usable in the scverse ecosystem.&#32;

**AI proteomics: from protein identification to virtual cells.** Sun Y, Jun A, ..., Mann M, Zhang B and Guo T. *Nat Methods 2026;23:1697-1709* ([DOI](https://doi.org/10.1038/s41592-026-03085-y)). Perspective on where AI is driving proteomics, from peptide identification to AI virtual cells.&#32;

**Deep Learning-Driven Fragment Ion Selection for Improved Quantification in MS based Proteomics.** Vu DT, Wallmann G, Thielert M, ..., Mann M. *bioRxiv 2026.01.08.698341* ([DOI](https://doi.org/10.64898/2026.01.08.698341)). QuantSelect, a deep learning framework that combines fragment-ion quality features into one quality score before label-free quantification, to improve quantification accuracy and reliability.&#32;

**FastaLake selects compact metaproteomic databases from large sequence reservoirs by de novo peptide lookup.** Treit PV, Rosenberger FA, ..., Mann M (25 authors). *bioRxiv 2026.10.08.757395* ([DOI](https://doi.org/10.64898/2026.10.08.757395)). Open-source software that uses AlphaNovo de novo peptide predictions to select compact protein databases for metaproteomics. In two stool cohorts it identified about as many peptides as matched metagenomic databases, and 20-35% more in intestinal fluid, at the same 1% peptide FDR; compact databases also allowed non-specific searches of all 347 CapScan acquisitions. Code: [MannLabs/fasta-lake](https://github.com/MannLabs/fasta-lake).

## Applications in Biology and Medicine

Spatial proteomics resolved cell types in tissue, from the human body atlas to liver, plaques and α-synuclein inclusions; high-throughput workflows profiled thousands of patients, yielding biomarkers for multiple sclerosis and Parkinson’s disease.

### Disease Biology and Spatial Proteomics

**A cell type-resolved proteomic atlas of the human body.** Weiss CAM, Sjöstedt E, Debnath A, ..., Uhlén M, Mann M. *bioRxiv 2026.05.26.727663* ([DOI](https://doi.org/10.64898/2026.05.26.727663)). DVP atlas of 27 cell types across 14 tissues from a healthy donor, quantifying about two-thirds of human protein-coding genes (up to 8,500 per cell type). Integration into the Human Protein Atlas shows that RNA-protein concordance depends on pathway rather than cell identity, and reveals cancer-testis antigens in oocytes that bulk profiling misses.

**Single-cell spatial proteomics maps human liver zonation patterns and their vulnerability to disruption in tissue architecture.** Weiss CAM, Brown LA, Miranda L, ..., Rosenberger FA, Porat-Shliom N, Mann M. *Nat Metab 2026 Mar;8(3):741-756* ([DOI](https://doi.org/10.1038/s42255-026-01459-2)). Maps hepatocyte zonation at single-cell resolution and its vulnerability to disrupted tissue architecture.&#32;

**Proteomics reveals spatial and molecular heterogeneities in advanced atherosclerotic carotid artery plaques.** Sinha A, Sachs N, Kratz E, ..., Maegdefessel L, Mann M. *Nat Cardiovasc Res 2026 Jul;5(7):605-623* ([DOI](https://doi.org/10.1038/s44161-026-00827-1)). Laser-microdissection spatial proteomics on 112 advanced carotid plaques reveals distinct molecular subtypes within plaque subregions and candidate markers of vulnerability.&#32;

**Deep Visual Proteomics links vascular smooth muscle cell phenotypes to atherosclerotic plaque stability.** Kratz E, Sinha A, Adeshara T, ..., Maegdefessel L, Mann M. *bioRxiv 2026.07.17.738909* ([DOI](https://doi.org/10.64898/2026.07.17.738909)). DVP of more than 500 smooth muscle cell neighborhoods across 24 human carotid plaques links smooth muscle cell plasticity to plaque instability.

**Aggregate Deep Visual Proteomics reveals selective organization of α-synuclein inclusions.** Oeller M, Vasconez Grunauer S, Sitron CS, ..., Lashuel HA, Hartl FU, Mann M. *bioRxiv 2026.10.30.763157* ([DOI](https://doi.org/10.64898/2026.10.30.763157)). Aggregate DVP uses ultrasensitive mass spectrometry to profile laser-microdissected α-synuclein inclusions against the rest of the same cell or a matched host, to test whether inclusions are protective deposits, toxic species or failed degradation products.&#32;

### Clinical and Population Proteomics

From cerebrospinal fluid to urine and plasma, we pushed proteomics toward routine clinical use, with biomarkers for multiple sclerosis and Parkinson’s disease and a framework for personalized diagnostics. \[INTERNAL, keep only if cleared: We also completed the proteomic measurements for what is, to our knowledge, the largest plasma proteomics study of adverse pregnancy outcomes, carried out with partners in a multi-country consortium funded by the Gates Foundation.\]

**Large-scale proteomics across neurological disorders uncovers biomarker panel and targets in multiple sclerosis.** Bader JM, Makarov C, Richter S, ..., Hemmer B, Mann M. *Cell 2026 Apr 2;189(7):2128-2147* ([DOI](https://doi.org/10.1016/j.cell.2026.01.017)). A high-throughput CSF workflow quantifies about 1,500 proteins per sample across 5,000 individuals with neurological disorders; an improved analysis quantifies about 2,100 proteins per sample and derives a 22-protein panel that distinguishes MS from related inflammatory diseases, validated with a targeted assay in an independent cohort.&#32;

**An adaptive, continuous-learning framework for clinical decision-making from proteome-wide biofluid data.** Müller-Reif JB, Albrecht V, Brennsteiner V, ..., Wewer Albrechtsen NJ, Pangratz-Führer S, Mann M. *Nat Commun 2026 Jan 27;17(1):1105* ([DOI](https://doi.org/10.1038/s41467-025-67968-y)). Adaptive diagnostic framework (ADAPT-MS) for personalized clinical testing from plasma and CSF.&#32;

**Multi-cohort, cross-species urinary proteomics reveals signatures of LRRK2 dysfunction in Parkinson's disease.** Vu D-T, Sibran W, Metousis A, ..., Mann M, Karayel O. *Mol Syst Biol 2026 May;22(5):712-737* ([DOI](https://doi.org/10.1038/s44320-026-00190-0)). Urinary proteomics of more than 1,200 people across three cohorts, plus rat models, identifies a protein panel of LRRK2 dysfunction that reverses with kinase inhibition, supporting non-invasive monitoring of LRRK2-directed therapies.&#32;

**Multi-platform plasma proteomics reveals orthogonal metabolic signatures distinguishing elite athletic phenotypes.** Albrecht V, Murgia M, Schranner D, ..., Wackerhage H, Mann M. *bioRxiv 2026.02.05.704017* ([DOI](https://doi.org/10.64898/2026.02.05.704017)). Plasma proteomics across platforms distinguishes metabolic signatures of elite athletic phenotypes.&#32;

**Scalable clinical proteomics from DNA/RNA extraction flowthroughs enables integrated proteogenomic profiling from a single cancer biopsy.** Mundt F, Bach Nielsen A, Wang J, ..., Rohrberg K, Mann M. *Clin Proteomics 2026 Sep 20;23(1):45* ([DOI](https://doi.org/10.1186/s12014-026-09632-1)). Proteomics from the flowthrough of DNA/RNA extraction enables integrated proteogenomic profiling from a single cancer biopsy.

## Training and Recognition

**Gairdner International Award.** In March 2026, Matthias Mann was named a recipient of the Canada Gairdner International Award, together with John R. Yates III and Ruedi Aebersold, for establishing the foundations of modern systems proteomics.

**400,000 citations.** In October 2026, Matthias Mann’s work passed 400,000 citations on Google Scholar. \[VERIFY: figure and date on Google Scholar.\]

Five PhD students have graduated this year: Duc Tung Vu, Andreas Metousis, Maximilian Zwiebel, Caroline Weiss, Peter Treit.

HUPO 2026 in Singapore: Katherine Madden won the Poster Competition, Elena Kratz was runner-up, and Kathrin Korff was runner-up in the Thesis Competition.

scVerse conference 2026: Vincenth Brennsteiner won the third place for his talk on AlphaPeptTools and Lucas Diedrich won third place in the poster competition. 

Junior Scientist Publication Award of the Max Planck Institute of Biochemistry: Caroline Weiss and Jakob Bader were recognized for their research, published in Nature Metabolism and Cell.&#32;

New grants: in May 2026, Aligning Science Across Parkinson’s (ASAP), in partnership with The Michael J. Fox Foundation, awarded the lab two grants for Parkinson’s disease research (see above).