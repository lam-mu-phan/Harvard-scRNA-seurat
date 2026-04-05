This is my organized note from **[Harvard's scRNA analyis tutorial](https://hbctraining.github.io/Intro-to-scRNAseq/schedule/links-to-lessons.html)**.

Download the scRNA data by click on "Download this project" link on the webpage above, then unzip the folder until you can see 3 folders "data", "figures", "results". Then open "single_cell_rnaseq.Rproj" which will open Rstudio. Afterthat, create a new R script file to run the below commands.

For this workshop we will be working with a single-cell RNA-seq dataset which is part of a larger study from **[Kang et al, 2017](https://www.nature.com/articles/nbt.4042)**. The data is composed of pooled **Peripheral Blood Mononuclear Cells (PBMCs) taken from eight lupus patients**, split into **control** and **interferon beta-treated (stimulated)** conditions.

This dataset is available on GEO (GSE96583), however the available counts matrix lacked mitochondrial reads, so Harvard team downloaded the BAM files from the SRA (SRP102802). These BAM files were converted back to FASTQ files, then run through Cell Ranger to obtain the count data that we will be using.

Overall scRNA analysis workflow can be viewed **[here](https://hbctraining.github.io/Intro-to-scRNAseq/lessons/14_scRNAseq_workflow.html)**.

Since Harvard's tutorial includes 2 methods of normalization (NormalizedData vs. SCTransform) followed by 2 methods of integration (CCA vs. Harmony), I will organize these methods into 3 paths: 

- Path 1. NormalizedData
- Path 2A: SCTransform + CCA
- Path 2B: SCTransform + Harmony

### NormalizeData():

1. Classic log-normalization method in Seurat
2. Usually followed by FindVariableFeatures() and ScaleData()
3. Simpler, faster, and easier to understand

### SCTransform():

1. A newer normalization method based on variance-stabilizing modeling
2. Replaces NormalizeData(), FindVariableFeatures(), and often ScaleData()
3. Usually handles technical noise better, especially sequencing depth effects
4. Often gives cleaner clustering and integration results, but is a bit more computationally intensive

### CCA (canonical correlation analysis) :

1. Integrates datasets at the gene expression level
2. Uses anchors (cell–cell correspondences) to align datasets
3. Produces a corrected expression matrix (integrated assay)
4. Strong for complex batch effects, but more computationally heavy
5. Integration is done before downstream steps (PCA, clustering)

### Harmony:

1. Integrates at the embedding level (PCA space), not raw expression
2. Use soft clustering (k-means–like) to remove batch effects
3. Keeps original expression data unchanged
4. Faster, scalable, and easy to apply
5. Integration happens after PCA
