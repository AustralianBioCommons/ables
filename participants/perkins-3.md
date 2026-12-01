---
title: Rare Disease Genetics and Functional Genomics Group
description: We are reanalysing short read genome sequencing data from unsolved rare disease patients by leveraging T2T-CHM13 and HPRCv2.0 for realignment and subsequent short and structural variant (SV) calling workflows.
toc: false
type: ABLeS Participant
page_id: perkins-3
---

## Project title

Realignment of short-read genome sequencing data from unsolved rare disease patients to the HPRCv2 pangenome, T2T-CHM13 and GRCh38

## Collaborators and funding

- Harry Perkins Institute of Medical Research, The University of Western Australia

Chiara is supported by the Australian Government research training program fees offset and stipend scholarship, as well as the Jean Rogerson HDR Scholarship and the Jock and Marjorie Hetherington HDR Top-Up Scholarship.

## Contact(s)

- Chiara Folland, Harry Perkins Institute of Medical Research, <chiara.folland@perkins.org.au>

- Gavin Monahan, Harry Perkins Institute of Medical Research, <gavin.monahan@perkins.org.au>

- Gina Ravenscroft, Harry Perkins Institute of Medical Research, <gina.ravenscroft@perkins.uwa.edu.au>

## Project description and aims

In 2022, the Telomere-to-Telomere (T2T) Consortium released the world’s first complete sequence of the human reference genome, T2T-CHM13 (Nurk et al., 2022). Compared to GRCh38, the T2T-CHM13 reference resolves the remaining 8% of the genome, corrects structural errors, and adds almost 200 Mb of sequence (Nurk et al., 2022). As demonstrated by the T2T Consortium, use of T2T-CHM13v2 improves short-read sequencing (SRS)-based read mapping and genome-wide SNV, indel, and SV discovery across globally diverse cohorts (Aganezov et al., 2022).

In 2023, the Human Pangenome Reference Consortium (HPRC), released the first draft of the human pangenome reference, which contains 47 highly accurate and near-complete diploid human genome assemblies from a cohort of genetically diverse individuals from the 1KGP (Liao et al., 2023). More recently, the HPRC released a second-phase pangenome reference, expanding the graph to include 230 haplotype assemblies (Lucas et al., 2026).  Application of these draft pangenomes to downstream SRS analysis workflows has demonstrated improved performance for both small variant and SV calling, compared with conventional GRCh38-based linear reference analyses (Liao et al., 2023; Lucas et al., 2026).

Numerous studies have demonstrated the diagnostic utility of periodic re-analysis of short-read genome and exome data. We plan to reanalyse existing genomic SRS data from 69 rare disease families (234 samples) by leveraging the complete reference genome, T2T-CHM13v2, and the draft human pangenome (HPRCv2.0) for read realignment and subsequent short variant and SV calling, including the use of pangenome-aware DeepVariant. The aim is assess whether this realignment strategy can yield novel diagnoses in this cohort that would have been otherwise missed using the outdated (GRCh38) reference model.

For realignment to T2T-CHM13 and HPRCv2.0 we will use bwa-mem2 and vg giraffe, respectively. For the latter, we will surject graph alignments to GRCh38 reference paths for compatibility with conventional variant calling workflows. Small variant calling will be performed using pangenome-aware DeepVariant with GLnexus. SV calling will be performed using Dysgu, Manta and GATK-CNV, respectively. We have developed a custom R Shiny platform for variant filtering, as available programs do not support newer reference assemblies.

## How is ABLeS supporting this work?

This work is supported through the Production Bioinformatics scheme provided by ABLeS. This inbcludes access to compute resources and storage systems.

## Expected outputs enabled by participation in ABLeS

At least one publication of our analysis (as outlined) to be published online. Manuscripts will be made available open access in bioRxiv prior to acceptance in a journal https://www.biorxiv.org/

<br/>

> _These details have been provided by project members at project initiation. For more information on the project, please consult the contact(s) or project links above._
