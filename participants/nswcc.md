---
title: Martin Widschwendter, Daffodil Centre/Cancer Council NSW
description: This project will generate and analyse DNA methylation and mutation data from breast cancer cohorts to identify novel biomarkers for personalised cancer risk prediction and prevention.
toc: false
type: ABLeS Participant
page_id: nswcc
---

## Project title

Epigenomic Biomarkers for Personalised Cancer Prevention

## Collaborators and funding

- The Daffodil Centre (Cancer Council NSW): [https://daffodilcentre.org/](https://daffodilcentre.org/)

- Ramaciotti Centre for Genomics (UNSW): [https://www.unsw.edu.au/science/ramaciotti](https://www.unsw.edu.au/science/ramaciotti)

Funding: Existing funding from Cancer Council NSW.

## Contact(s)

- Prof. Martin Widschwendter (Director, Lead CI), Daffodil Centre, <martin.widschwendter@sydney.edu.au>

- Dr. Adarsh Kumbhari (Lead Bioinformatician), Daffodil Centre, <adarsh.kumbhari@nswcc.org.au> 

- Dr. Sam Lee (Data Manager), Daffodil Centre, <samantha.lee@nswcc.org.au>

- Dr. Rachel Jaros (Head of Research Translation), Daffodil Centre, <rachel.jaros@nswcc.org.au>

## Project description and aims

Cancer prevention is limited by an inability to accurately identify the individuals most likely to develop disease. Current clinical, epidemiological and polygenic risk models fail to capture the cumulative effects of an individual’s specific environmental, lifestyle and biological exposures. By contrast, DNA methylation provides a molecular footprint of these exposures, offering a direct measure of realised cancer risk. 

We have previously shown that DNA methylation in accessible surrogate tissues reads out cancer risk in inaccessible target tissues (Barrett et al., Nat Commun 2022; Herzog et al., Nat Commun 2025). Yet, whether risk is carried by methylation marks on a subset of alleles and cells is unknown. Resolving this would enable earlier, more accurate risk stratification. However, measuring allele-specific methylation requires genotype on the same molecule, which neither arrays nor conversion-based sequencing (WGBS, EM-seq) can reliably provide. 

Recent advances in sequencing, such as Illumina’s 5-base technology, now read genetic variation and DNA methylation from the same molecule, exposing epigenetic signatures of risk that were previously hidden. Translating these signatures into biomarkers for personalised risk stratification and prevention requires an integrated computational framework that handles thousands of whole-genome samples. Here, we will build this framework and apply it through three specific aims: 

Aim 1: Build a scalable pipeline that maps allele-specific methylation across cohorts. We will process ~3,000 deeply sequenced (100x coverage – for some even higher) buccal, cervicovaginal and blood samples from age-matched cases and controls (breast, ovarian, cervical prostate cancer and ultrahigh risk individuals with a Li Fraumeni Syndrome), with 5-base sequencing, using reproducible Nextflow workflows tuned on pilot benchmarks of runtime, memory and I/O. This will deliver an efficient, reusable pipeline for a new data modality, designed to handle biobank-scale cohorts. 

Aim 2: Link methylation to alleles, controlling for cell composition and tissue. We will extract methylation patterns from each read and link them to alleles through heterozygous variants, parallelised by sample and genomic region. We will adjust for cell composition using established reference-based deconvolution (EpiDISH; Loyfer et al., Nature 2023) and for tissue, testing which alleles and cells carry risk. 

Aim 3: Train and validate machine-learning models of cancer risk from allele-specific methylation. We will train models on Aim 2 features using nested cross-validation parallelised across folds, then validate them in prospective samples from a Scandinavian biobank against current methylation indices. This tests whether allele-specific methylation predicts future cancer earlier and more accurately, targeting prevention to those who need it. 

Together, these aims establish a scalable pipeline for a new sequencing modality, and the evidence base for earlier, more accurate identification of people at high risk of cancer.

## How is ABLeS supporting this work?

This work is supported through the Production Bioinformatics scheme provided by ABLeS. This inbcludes access to compute resources and storage systems.

## Expected outputs enabled by participation in ABLeS

Participation in ABLeS will enable the first large-scale analysis of integrated DNA methylation and mutation data generated within a single sequencing workflow. Expected outputs include peer-reviewed publications and conference presentations, with findings disseminated in leading scientific journals and conferences.

<br/>

> _These details have been provided by project members at project initiation. For more information on the project, please consult the contact(s) or project links above._
