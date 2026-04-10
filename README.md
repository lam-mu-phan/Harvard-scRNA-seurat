Requirement for this tutorial: Know how to use RStudio. 
Recommendation: Go through **[this tutorial](https://github.com/lam-mu-phan/scRNA-Seurat)** first to familarize yourself with the standard scRNA analyis workflow.

## This Git repo contains 2 notebooks:

### 1/ "Intro-scRNA.pdf" is my organized note from this [Harvard's scRNA analyis tutorial](https://hbctraining.github.io/Intro-to-scRNAseq/schedule/links-to-lessons.html).

Download the scRNA data by click on "Download this project" link on the webpage above, then unzip the folder until you can see 3 folders "data", "figures", "results". Then open "single_cell_rnaseq.Rproj" which will open Rstudio. Afterthat, create a new R script file to run the below commands.

For this analysis, we will be working with a single-cell RNA-seq dataset which is part of a larger study from **[Kang et al, 2017](https://www.nature.com/articles/nbt.4042)**. The data is composed of pooled **Peripheral Blood Mononuclear Cells (PBMCs) taken from eight lupus patients**, split into **control** and **interferon beta-treated (stimulated)** conditions.

This dataset is available on GEO (GSE96583), however the available counts matrix lacked mitochondrial reads, so Harvard team downloaded the BAM files from the SRA (SRP102802). These BAM files were converted back to FASTQ files, then run through Cell Ranger to obtain the count data that we will be using.

Overall scRNA analysis workflow can be viewed **[here](https://hbctraining.github.io/Intro-to-scRNAseq/lessons/14_scRNAseq_workflow.html)**.

This workshop prepares you for downstream analyses, such as differential gene expression (DGE) analysis which will be covered in the 2nd notebook.

### 2/ "DGE-scRNA.pdf" is my organized note from this [Harvard's scRNA analyis tutorial](https://hbctraining.github.io/Pseudobulk-for-scRNAseq/lessons/01_setup_intro_dataset.html)

Before starting this tutorial, I highly recommend going through the **[Harvard’s Intro to scRNA analysis
tutorial](https://hbctraining.github.io/Intro-to-scRNAseq/schedule/links-to-lessons.html)** above to learn how to do clustering and annotation. For this workshop, we will be using the clustered data set as a starting point to demonstrate various approaches for identifying differentially expressed genes in single cell RNA-seq data.

Differential gene expression (DGE) analysis requires multiple replicates per condition, we will be using the single-cell RNA-seq dataset from **[Shamsi et al (2021)](https://www.nature.com/articles/s42255-021-00373-z)**. The primary focus of this study was to evaluate the **changes in brown adipose tissue (BAT) at different temperatures**.

The mice used in this study were housed in 4 different temperature conditions:

- TN: 30 °C for 7 days
- RT: 22 °C
- cold2: 5 °C for 2 days
- cold7: 5 °C for 7 days

There are 4 replicates (samples) per condition, except cold2 which has 3 replicates. For this tutorial, we’ll focus on 2 conditions (cold7 and TN) for vascular smooth muscle cell (VSM). The 2 methods of **differential gene expression** discussed in this tutorial are: FindMarkers and DESeq2. However, **DESeq2 method is better and is recommended**.

This tutorial also include **differential abundance (DA) analysis**. DA analysis helps us see what cell types are more abundant in what experimental conditions, while also giving us statistical significance for those changes.

For this workshop, we will be working within an RStudio project. Download data and RStudio set up from **[this link](https://www.dropbox.com/scl/fi/c3ggrdttuk3cqovqocy1a/Pseudobulk_workshop.zip?rlkey=nehku3i8mrtkbibe4wvt04n40&st=t8noj7w8&dl=1)**. Unzip the downloaded folder until you see the “Pseudobulk_workshop.Rproj”. Open this Pseudobulk_workshop.Rproj”.

Since this is a fairly dense tutorial, I recommend looking through the About and Conclusion sections of my "DGE-scRNA.pdf" before diving into the analysis.
