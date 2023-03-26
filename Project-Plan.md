## What is the project plan?
The project plan is a summary of intended steps that will be taken in this project. It features a summary of the project and it's goals. Step that have been/ are planned to be taken in order to reach an answer to the formulated goal of the project. Estimates of how long each step will take what of these steps might be bottlenecks, and a general time-frame for when the step should be taken.

# The plan
**Project Title**: Draft genome assembly and transcriptomic analysis of Durio zibethinus Musang King cultivar

**Goal with project**: To generate a high-quality draft genome assembly of the Durio zibethinus Musang King cultivar, and to perform transcriptomic analysis to investigate the differential expression of genes in different plant organs from two different Durio zibethinus cultivars.

---
 
### Methodology:
#### **Draft Genome Assembly**
**1. Reads preprocessing**
1. Quality control of PacBio and Illumina reads using FastQC
2. Trimming of PacBio and Illumina reads using Trimmomatic
3. Quality check of trimmed reads using FastQC

**2. Genome assembly of PacBio reads**
1. Assembly of PacBio reads using Canu
2. Polishing of PacBio assembly using Arrow
3. Correction of PacBio assembly using Illumina reads using Pilon

**3. Assembly quality assessment**
1.Quality assessment of the genome assembly using QUAST
2.Evaluation of assembly completeness using BUSCO

**4. Structural and functional annotation**
1. Structural annotation of the genome assembly using MAKER
2. Functional annotation of the genome using InterProScan and Blast2GO

#### **Transcriptomic analysis**
**1. Differential expression analyses**
1. Quality control of transcriptome reads using FastQC
2. Assembly of transcriptome reads using Trinity
3. Quantification of gene expression using RSEM
4. Identification of differentially expressed genes using DESeq2
5. Gene ontology and pathway analysis of differentially expressed genes using Blast2GO and KEGG

---

Deliverables:

High-quality draft genome assembly of the Durio zibethinus Musang King cultivar
Transcriptome assembly and gene expression quantification data for different plant organs from two Durio zibethinus cultivars
Structural and functional annotation of the genome assembly
Differential expression analysis of genes in different plant organs from two Durio zibethinus cultivars
Risks and Mitigation:

Risk: Low quality of sequencing data
Mitigation: Perform extensive quality control and trimming of the sequencing data to remove low quality reads and minimize errors
Risk: Technical difficulties with the genome assembly
Mitigation: Use multiple assembly programs and evaluate the quality of the assemblies using multiple metrics to ensure a high-quality assembly is obtained
Risk: Insufficient resources for transcriptome sequencing and analysis
Mitigation: Optimize the sequencing strategy and prioritize analysis based on scientific objectives and available resources
Expected Outcomes:

A high-quality draft genome assembly of the Durio zibethinus Musang King cultivar
Insights into the genetic basis of phenotypic differences between different Durio zibethinus cultivars
Identification of candidate genes involved in important agronomic traits in Durio zibethinus
