# Turmeric Transcriptomics: Rhizome vs Leaf Differential Expression

## 📖 Overview
This project analyzes publicly available microarray data (GSE16733) from turmeric (*Curcuma longa*) to identify genes differentially expressed between rhizome and leaf tissues.

## 🧬 Methods
- **Data Source:** NCBI GEO (GSE16733)
- **Platform:** GPL8746 Gang Lab (Agilent)_Z.Officinale/C.Longa_15K array
- **Analysis:** Differential expression with limma (R/Bioconductor)
- **Visualization:** Volcano Plot with ggplot2
- **Significance Threshold:** p < 0.05, |logFC| > 1

## 📊 Results
- Identified **100+ genes** with statistically significant differential expression (p < 0.05)
- Top hit: `pGT1_01150_01` (logFC = -0.74, p = 7.52e-07)
- Genes identified include candidates potentially involved in secondary metabolite biosynthesis

## 📁 Files
- `analysis.R` - Complete R script
- `differential_expressions.csv` - Full results table
- `volcano_plot_final.png` - Publication-ready Volcano Plot

## 🛠️ Tools Used
- **R 4.6.1** - Statistical computing
- **limma** - Linear models for microarray data
- **GEOquery** - GEO data retrieval
- **ggplot2** - Data visualization

## 🔗 Related Work
This analysis is part of a manuscript in preparation:
*"Comparative Genomic Mining of Biosynthetic Gene Clusters and Antioxidant Pathways in Curcuma longa, Azadirachta indica, and Camellia sinensis"*

## 📝 Author
**Talha Ayub**  
BS Biochemistry (2022-2026), PMAS-AAUR  
[LinkedIn](https://linkedin.com/in/talhaayub597) | [GitHub](https://github.com/talhaayub597) | [ORCID](https://orcid.org/0009-0000-0869-6338)

---
*Completed: August 2026*
