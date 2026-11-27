# R DESeq2 and Functional Enrichment Container

A reproducible Singularity container for RNA-seq differential expression analysis and functional enrichment using R and Bioconductor.

This container provides a ready-to-use R environment with commonly used statistical, visualization, and bioinformatics packages for transcriptomic data analysis.

## Features

- Reproducible R environment using Singularity.
- RNA-seq differential expression analysis using DESeq2.
- Functional enrichment analysis using clusterProfiler.
- Gene Ontology (GO) and pathway enrichment.
- KEGG and Reactome pathway analysis.
- Publication-quality plots and visualizations.
- Support for human and mouse gene annotation databases.

## Software and Environment

| Component | Version |
|---|---|
| Base image | rocker/r-ver:4.5.1 |
| R | 4.5.1 |
| Bioconductor | 3.22 |
| Container format | Singularity / Apptainer |

## Installed R Packages

### Differential Expression and Statistical Analysis
- DESeq2
- Rsubread
- GenomicFeatures
- fgsea

### Functional Enrichment
- clusterProfiler
- enrichplot
- DOSE
- ReactomePA
- pathview
- AnnotationDbi

### Annotation Databases
- org.Hs.eg.db
- org.Mm.eg.db
- TxDb.Hsapiens.UCSC.hg38.knownGene

### Visualization
- ggplot2
- pheatmap
- ggrepel
- ggpubr
- RColorBrewer
- viridis
- ComplexHeatmap
- patchwork

### Data Handling and Reporting
- tidyverse
- data.table
- openxlsx
- optparse
- rmarkdown
- knitr
- scales

Other supporting dependencies are included in the container definition.

## Repository Structure

```text
R-DESeq2-Functional-Enrichment-Container/
│
├── R_packages.def
├── README.md
└── .gitignore
```

## Requirements

- Linux operating system
- Singularity or Apptainer
- Internet connection for building the container

## Build Instructions

Clone the repository:

```bash
git clone https://github.com/meghamahesh0205/R-DESeq2-Functional-Enrichment-Container.git

cd R-DESeq2-Functional-Enrichment-Container
```

Build the container:

```bash
sudo singularity build R_packages.sif R_packages.def
```

The resulting `R_packages.sif` file contains the configured R and Bioconductor environment.

If you use Apptainer, replace `singularity` with `apptainer` in the commands.

## Usage

### 1. Start an R session

```bash
singularity exec R_packages.sif R
```

### 2. Run an R script

```bash
singularity exec R_packages.sif Rscript analysis.R
```

### 3. Access files from your working directory

```bash
singularity exec --bind "$PWD":/data R_packages.sif R
```

Inside R, access files under:

```r
setwd("/data")
```

### 4. Verify installed packages

```bash
singularity exec R_packages.sif R -e 'library(DESeq2); library(clusterProfiler); sessionInfo()'
```

## Reproducibility

The container definition file (`R_packages.def`) specifies the base image, installation steps, and package dependencies.

A package version record is also generated during the container build at:

```text
/opt/container-info/package_versions.tsv
```

This helps document the software environment used for analysis.

## Important Notes

- The generated `.sif` image is not included in this repository because of its large file size.
- Users can build their own container using `R_packages.def`.
- No patient, client, or proprietary datasets are included.
- The container is intended as a reusable software environment; analysis scripts and input datasets should be maintained separately.

## Author

**Megha Mahesh**  
Bioinformatics Analyst

GitHub: https://github.com/meghamahesh0205

---

Contributions and suggestions are welcome.
