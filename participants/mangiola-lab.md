---
title: Mangiola Laboratory - SAiGENCI; AU
description: This project will develop a computational framework to estimate gene importance in cell foundation models by evaluating how gene-expression perturbations affect cellular embeddings. By combining automatic differentiation and probabilistic analysis, it will identify influential genes, gene–gene dependencies and alternative molecular programmes that produce similar cellular representations, with an initial focus on cancer-associated states.
toc: false
type: ABLeS Participant
page_id: mangiola-lab-1
---

## Project title

Probabilistic Gene Importance Estimation in Cell Foundation Models

## Collaborators and funding

- Haroon Shakeel, Yingnan Gao, Partially Funded by CZI grant EOS6 (313919/Z/24/Z)

## Contact(s)

- Stefano Mangiola, <stefano.mangiola@adelaide.edu.au>
- Haroon Shakeel, <haroon.shakeel@adelaide.edu.au>
- Yingnan Gao, <yingnan.gao@adelaide.edu.au>

## Project description and aims

Cell foundation models are increasingly used to represent cellular identity and interpret gene-expression programmes. However, current gene-importance methods often evaluate genes individually, providing limited insight into how gene contributions depend on one another or how different combinations of genes influence the same cellular representation.

This project aims to develop a computational framework for estimating gene importance through systematic perturbation of gene expression and evaluation of the resulting cell embeddings. By combining pretrained cell foundation models, automatic differentiation and probabilistic analysis, the framework will quantify gene-specific constraints on cellular representations and characterise dependencies between gene perturbations. This will enable the identification of influential genes, compensatory relationships and alternative gene programmes associated with similar cellular states.

The project has four main aims:

1. Estimate gene importance: quantify how strongly individual gene perturbations affect learned cellular representations across defined perturbation ranges.
2. Characterise gene dependencies: identify correlated and conditional relationships between gene perturbations, highlighting potential compensation and cooperation.
3. Explore alternative molecular programmes: determine whether distinct combinations of gene perturbations can produce similar cellular representations.
4. Benchmark and validate the framework: compare results with established gradient-based attribution and in-silico perturbation methods, assessing reproducibility and agreement with experimentally measured perturbation data.

Initial analyses will focus on cancer-associated cellular states, using pretrained foundation models and publicly available single-cell datasets. The project will require repeated model inference, automatic differentiation and probabilistic exploration across high-dimensional perturbation spaces. NCI computing infrastructure will enable scalable GPU-based analysis, evaluation of multiple model configurations and systematic benchmarking across cells and datasets.

The expected impact is a more comprehensive understanding of gene importance in foundation-model representations, moving beyond independent gene rankings to examine dependencies and alternative combinations of molecular changes. The resulting framework could improve the interpretation of cellular foundation models and help prioritise candidate genes and gene programmes for experimental investigation.

## How is ABLeS supporting this work?

This work is supported through the Production Bioinformatics scheme provided by ABLeS. This inbcludes access to compute resources and storage systems.

## Expected outputs enabled by participation in ABLeS

Expected outputs include a reproducible computational framework for gene-importance estimation using cell foundation models, documented analysis workflows, and benchmark results comparing the approach with existing gradient-based attribution and in-silico perturbation methods. The implementation, source code and user documentation will be made publicly available through GitHub, with a versioned software release and DOI archived through Zenodo. Reproducible workflows, benchmark results and relevant analysis outputs will be deposited in an appropriate public repository, subject to dataset licensing and access restrictions. Scientific findings will be disseminated through a peer-reviewed publication and, where appropriate, a preprint. These outputs will provide an accessible resource for researchers investigating gene importance, gene–gene dependencies and cellular representations, and will support transparent evaluation and reuse by the computational biology community.

<br/>

> _These details have been provided by project members at project initiation. For more information on the project, please consult the contact(s) or project links above._
