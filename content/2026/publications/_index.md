---
title: MannLabs @2026
description: The Year 2026 in Review
toc: true
---



## Technology Advances

In 2026 the lab added new tools for sensitive, scalable and multimodal proteomics. HIP-MS is an ultra-high-throughput affinity-enrichment platform for interactome profiling, and in situ polymerized monolith tips make sample preparation reproducible and format-flexible, with a focus on biofluids. With SCIEX, we also advanced scanning DIA on the new ZenoTOF 8600 system, which records a precursor dimension for every fragment at tenfold higher ion flux. A new spatial proteogenomics workflow measures genome and proteome from the same cells, and matched single-cell proteome and transcriptome data show that the proteome defines cellular state while the transcriptome marks transitions. On the software side, AlphaPeptTools brings MS-based proteomics analysis into the scverse ecosystem, QuantSelect improves fragment-ion selection for quantification, and FastaLake builds compact search databases from de novo peptide evidence. Our Nature Methods Perspective sets out how AI is moving proteomics from protein identification toward virtual cells. These advances build the foundational platforms for future technological advances and biological insights in the lab.

{{< citation-group heading="Proteomics Methods" >}}
{{< citation title="HIP-MS: An ultra-high-throughput, sensitive, and versatile affinity enrichment platform for static and dynamic interactome profiling" authors="Grauvogel L, Zollbrecht E, Heymann T, et al., Mann M" journal="bioRxiv" issue="2026.06.03.729763" url="https://doi.org/10.64898/2026.06.03.729763" summary="Affinity enrichment platform for profiling static and dynamic protein interactomes." >}}
{{< citation title="In situ polymerized monolith tips for reproducible, format-flexible proteomic sample preparation applied to biofluids" authors="Korff K, Henneberg L, Oliinyk D, et al., Mann M, Müller-Reif JB" journal="bioRxiv" issue="2026.06.11.731522" url="https://doi.org/10.64898/2026.06.11.731522" summary="Monolith-based tips for reproducible sample preparation, applied to biofluids." >}}
{{< citation title="Scanning DIA on the ZenoTOF 8600 system records a precursor dimension for every fragment at tenfold higher ion flux" authors="Heymann T, Oliinyk D, Henneberg L, et al., Castro-Perez J, Mann M" journal="bioRxiv" issue="2026.03.12.711261" url="https://doi.org/10.64898/2026.03.12.711261" summary="Developed with SCIEX on its compact ZenoTOF 8600 system, scanning quadrupole DIA (ZT Scan DIA) outperforms conventional variable-window DIA in identifications and quantitative reproducibility, across applications from single cells to post-translational modifications." >}}
{{< citation title="Cell-type-resolved spatial proteogenomics from matched genome and proteome of the same cells" authors="Zwiebel M, Wahle M, Stadler R, et al., Nordmann TM, Mann M" journal="bioRxiv" issue="2026.07.09.737478" url="https://doi.org/10.64898/2026.07.09.737478" summary="Spatial workflow measuring genome and proteome from the same cells." >}}
{{< citation title="In the same cell, the proteome defines cellular state and the transcriptome marks transitions" authors="Thielert M, Ugur E, Zwiebel M, et al., Mann M" journal="bioRxiv" issue="2026.08.25.746940" url="https://doi.org/10.64898/2026.08.25.746940" summary="Matched single-cell proteome and transcriptome measurements." >}}
{{< /citation-group >}}

{{< citation-group heading="Bioinformatics and Software" >}}
{{< citation title="Tree-based quantification infers proteoform regulation in bottom-up proteomics data" authors="Ammar C, Thielert M, Weiss CAM, et al., Zeng W-F, Mann M" journal="bioRxiv" issue="2025.03.06.641844; provisionally accepted in Nature Biotechnology" url="https://doi.org/10.1101/2025.03.06.641844" summary="AlphaQuant organizes quantitative proteomics data into a hierarchical tree from fragments to genes, recovering up to 50-fold more regulated proteins than a state-of-the-art approach and identifying regulated proteoforms directly from bottom-up data." >}}
{{< citation title="AlphaPeptTools: scverse-native analysis of mass spectrometry-based proteomics" authors="Brennsteiner V, Diedrich L, Ben-Moshe S, et al., Theis FJ, Mann M" journal="bioRxiv" issue="2026.09.11.750886" url="https://doi.org/10.64898/2026.09.11.750886" summary="Analysis toolkit that makes MS-based proteomics data natively usable in the scverse ecosystem." >}}
{{< citation title="AI proteomics: from protein identification to virtual cells" authors="Sun Y, Jun A, et al., Mann M, Zhang B and Guo T" journal="Nat Methods" issue="2026;23:1697-1709" url="https://doi.org/10.1038/s41592-026-03085-y" summary="Perspective on where AI is driving proteomics, from peptide identification to AI virtual cells." >}}
{{< citation title="Deep Learning-Driven Fragment Ion Selection for Improved Quantification in MS based Proteomics" authors="Vu DT, Wallmann G, Thielert M, et al., Mann M" journal="bioRxiv" issue="2026.01.08.698341" url="https://doi.org/10.64898/2026.01.08.698341" summary="QuantSelect, a deep learning framework that combines fragment-ion quality features into one quality score before label-free quantification, to improve quantification accuracy and reliability." >}}
{{< citation title="FastaLake selects compact metaproteomic databases from large sequence reservoirs by de novo peptide lookup" authors="Treit PV, Rosenberger FA, et al., Mann M" journal="bioRxiv" issue="2026.10.08.757395" url="https://doi.org/10.64898/2026.10.08.757395" summary="Open-source software that uses AlphaNovo de novo peptide predictions to select compact protein databases for metaproteomics. In two stool cohorts it identified about as many peptides as matched metagenomic databases, and 20-35% more in intestinal fluid, at the same 1% peptide FDR; compact databases also allowed non-specific searches of all 347 CapScan acquisitions. Code: github.com/MannLabs/fasta-lake" >}}
{{< /citation-group >}}

## Applications in Biology and Medicine

Spatial proteomics resolved cell types in tissue, from the human body atlas to liver, plaques and α-synuclein inclusions; high-throughput workflows profiled thousands of patients, yielding biomarkers for multiple sclerosis and Parkinson’s disease.

{{< citation-group heading="Disease Biology and Spatial Proteomics" >}}
{{< citation title="A cell type-resolved proteomic atlas of the human body" authors="Weiss CAM, Sjöstedt E, Debnath A, et al., Uhlén M, Mann M" journal="bioRxiv" issue="2026.05.26.727663" url="https://doi.org/10.64898/2026.05.26.727663" summary="DVP atlas of 27 cell types across 14 tissues from a healthy donor, quantifying about two-thirds of human protein-coding genes (up to 8,500 per cell type). Integration into the Human Protein Atlas shows that RNA-protein concordance depends on pathway rather than cell identity, and reveals cancer-testis antigens in oocytes that bulk profiling misses." >}}
{{< citation title="Single-cell spatial proteomics maps human liver zonation patterns and their vulnerability to disruption in tissue architecture" authors="Weiss CAM, Brown LA, Miranda L, et al., Rosenberger FA, Porat-Shliom N, Mann M" journal="Nat Metab" issue="2026 Mar;8(3):741-756" url="https://doi.org/10.1038/s42255-026-01459-2" summary="Maps hepatocyte zonation at single-cell resolution and its vulnerability to disrupted tissue architecture." >}}
{{< citation title="Proteomics reveals spatial and molecular heterogeneities in advanced atherosclerotic carotid artery plaques" authors="Sinha A, Sachs N, Kratz E, et al., Maegdefessel L, Mann M" journal="Nat Cardiovasc Res" issue="2026 Jul;5(7):605-623" url="https://doi.org/10.1038/s44161-026-00827-1" summary="Laser-microdissection spatial proteomics on 112 advanced carotid plaques reveals distinct molecular subtypes within plaque subregions and candidate markers of vulnerability." >}}
{{< citation title="Deep Visual Proteomics links vascular smooth muscle cell phenotypes to atherosclerotic plaque stability" authors="Kratz E, Sinha A, Adeshara T, et al., Maegdefessel L, Mann M" journal="bioRxiv" issue="2026.07.17.738909" url="https://doi.org/10.64898/2026.07.17.738909" summary="DVP of more than 500 smooth muscle cell neighborhoods across 24 human carotid plaques links smooth muscle cell plasticity to plaque instability." >}}
{{< citation title="Aggregate Deep Visual Proteomics reveals selective organization of α-synuclein inclusions" authors="Oeller M, Vasconez Grunauer S, Sitron CS, et al., Lashuel HA, Hartl FU, Mann M" journal="bioRxiv" issue="2026.10.30.763157" url="https://doi.org/10.64898/2026.10.30.763157" summary="Aggregate DVP uses ultrasensitive mass spectrometry to profile laser-microdissected α-synuclein inclusions against the rest of the same cell or a matched host, to test whether inclusions are protective deposits, toxic species or failed degradation products." >}}
{{< /citation-group >}}

From cerebrospinal fluid to urine and plasma, we pushed proteomics toward routine clinical use, with biomarkers for multiple sclerosis and Parkinson’s disease and a framework for personalized diagnostics.

{{< citation-group heading="Clinical and Population Proteomics" >}}
{{< citation title="Large-scale proteomics across neurological disorders uncovers biomarker panel and targets in multiple sclerosis" authors="Bader JM, Makarov C, Richter S, et al., Hemmer B, Mann M" journal="Cell" issue="2026 Apr 2;189(7):2128-2147" url="https://doi.org/10.1016/j.cell.2026.01.017" summary="A high-throughput CSF workflow quantifies about 1,500 proteins per sample across 5,000 individuals with neurological disorders; an improved analysis quantifies about 2,100 proteins per sample and derives a 22-protein panel that distinguishes MS from related inflammatory diseases, validated with a targeted assay in an independent cohort." >}}
{{< citation title="An adaptive, continuous-learning framework for clinical decision-making from proteome-wide biofluid data" authors="Müller-Reif JB, Albrecht V, Brennsteiner V, et al., Wewer Albrechtsen NJ, Pangratz-Führer S, Mann M" journal="Nat Commun" issue="2026 Jan 27;17(1):1105" url="https://doi.org/10.1038/s41467-025-67968-y" summary="Adaptive diagnostic framework (ADAPT-MS) for personalized clinical testing from plasma and CSF." >}}
{{< citation title="Multi-cohort, cross-species urinary proteomics reveals signatures of LRRK2 dysfunction in Parkinson's disease" authors="Vu D-T, Sibran W, Metousis A, et al., Mann M, Karayel O" journal="Mol Syst Biol" issue="2026 May;22(5):712-737" url="https://doi.org/10.1038/s44320-026-00190-0" summary="Urinary proteomics of more than 1,200 people across three cohorts, plus rat models, identifies a protein panel of LRRK2 dysfunction that reverses with kinase inhibition, supporting non-invasive monitoring of LRRK2-directed therapies." >}}
{{< citation title="Multi-platform plasma proteomics reveals orthogonal metabolic signatures distinguishing elite athletic phenotypes" authors="Albrecht V, Murgia M, Schranner D, et al., Wackerhage H, Mann M" journal="bioRxiv" issue="2026.02.05.704017" url="https://doi.org/10.64898/2026.02.05.704017" summary="Plasma proteomics across platforms distinguishes metabolic signatures of elite athletic phenotypes." >}}
{{< citation title="Scalable clinical proteomics from DNA/RNA extraction flowthroughs enables integrated proteogenomic profiling from a single cancer biopsy" authors="Mundt F, Bach Nielsen A, Wang J, et al., Rohrberg K, Mann M" journal="Clin Proteomics" issue="2026 Sep 20;23(1):45" url="https://doi.org/10.1186/s12014-026-09632-1" summary="Proteomics from the flowthrough of DNA/RNA extraction enables integrated proteogenomic profiling from a single cancer biopsy." >}}
{{< /citation-group >}}

## Major Collaborations

Many of this year’s results grew out of collaborations. Within the Max Planck Institute of Biochemistry, we worked with Karsten Borgwardt, F. Ulrich Hartl and Brenda Schulman. In Munich, the multiple sclerosis CSF study was carried out with clinical partners at TUM and LMU in ClinSpect-M2, the BMBF-funded Clinical Mass Spectrometry Center Munich, and Lars Maegdefessel’s group (TUM/DZHK) co-led the carotid plaque work. With Mathias Uhlén and Cecilia Lindskog, our cell type atlas was integrated into the Human Protein Atlas.

Beyond our own papers, proteomics contributed to projects led by others: [a de novo insulin receptor agonist](https://doi.org/10.64898/2026.05.04.722722) with David Baker, Domenico Accili and Eunhee Choi labs; a genome-scale screen for retinal pigment epithelium resilience factors and [a functional atlas of viral microproteins](https://doi.org/10.64898/2026.08.23.746553) with Jonathan Weissman’s lab; and [a deep-learning analysis of 48,594 UK Biobank plasma proteomes](https://doi.org/10.1038/s41467-025-67235-0) led by Simon Rasmussen in Copenhagen.

## Training and Recognition

**Gairdner International Award.** In March 2026, Matthias Mann was named a recipient of the Canada Gairdner International Award, together with John R. Yates III and Ruedi Aebersold, for establishing the foundations of modern systems proteomics.

**400,000 citations.** In October 2026, Matthias Mann’s work passed 400,000 citations on Google Scholar.

Five PhD students have graduated this year: Duc Tung Vu, Andreas Metousis, Maximilian Zwiebel, Caroline Weiss, Peter Treit.

HUPO 2026 in Singapore: Katherine Madden won the Poster Competition, Elena Kratz was runner-up, and Kathrin Korff was runner-up in the Thesis Competition.

ESCP conference 2026: Lucas Diedrich won third place in the poster competition. 

scVerse conference 2026: Vincenth Brennsteiner won the third place for his talk on AlphaPeptTools and Lucas Diedrich won third place in the poster competition. 

Junior Scientist Publication Award of the Max Planck Institute of Biochemistry: Caroline Weiss and Jakob Bader were recognized for their research, published in Nature Metabolism and Cell.

New grants: in May 2026, Aligning Science Across Parkinson’s (ASAP), in partnership with The Michael J. Fox Foundation, awarded the lab two grants for Parkinson’s disease research (see above).

## Publication Summary by Journal

Eight papers with Mann as last, co-senior or corresponding author are listed (six research articles and two opinion pieces).

{{< centered-table >}}
| Journal | Count | Topic |
| --- | --- | --- |
| Cell | 1 | Multiple sclerosis CSF proteomics |
| Nature Metabolism | 1 | Liver zonation, single-cell spatial proteomics |
| Nature Communications | 1 | ADAPT-MS |
| Molecular Systems Biology | 1 | Urinary proteomics, LRRK2 and Parkinson's disease |
| Nature Cardiovascular Research | 1 | Carotid plaque spatial proteomics |
| Nature Methods | 1 | AI proteomics Perspective |
| Clinical Proteomics | 1 | Proteogenomics from a single cancer biopsy |
| Nature Biotechnology | 1 | Opinion piece |
{{< /centered-table >}}
