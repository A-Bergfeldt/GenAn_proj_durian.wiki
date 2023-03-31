## What is the Project Plan?
The project plan is a summary of intended steps that will be taken in this project. It features a summary of the project and it's goals. Step that have been/ are planned to be taken in order to reach an answer to the formulated goal of the project. Estimates of how long each step will take what of these steps might be bottlenecks, and a general time-frame for when the step should be taken.

# The Plan
**Project Title**: Draft genome assembly and transcriptomic analysis of a part of the genome of the Durio zibethinus Musang King cultivar

**Goal with Project**: To generate a high-quality draft genome assembly of scaffold 10 for Durio zibethinus Musang King cultivar, and to perform transcriptomic analysis to investigate the differential expression of genes in different plant organs from two different Durio zibethinus cultivars.

---
 
### Methodology:
#### **Draft Genome Assembly**
**1. Reads preprocessing**
1. Quality control of Illumina reads using FastQC
2. Trimming of Illumina reads using Trimmomatic
3. Quality check of trimmed reads using FastQC

**2. Genome assembly of PacBio reads**
1. Assembly of PacBio reads using Canu
2. Polishing of PacBio assembly using Arrow - OPTIONAL (just for fun)
3. Detect and mask repeats with RepeatMasker 
4. Align Illumina reads to genome using BWA
4. Correction of PacBio assembly using Illumina reads using Pilon, and BAM file from 2.4

**3. Assembly quality assessment**
1. Quality assessment of the genome assembly using QUAST

**4. Structural and functional annotation** (This is done after 1.1 of Transcriptomic Analysis)
1. Structural annotation of the genome assembly using BRAKER 
2. Functional annotation of the genome using eggNOG-mapper

#### **Transcriptomic Analysis**
**1. Differential expression analyses**
1. Assembly of transcriptome reads using Trinity
2. Align RNA data with STAR
3. Count reads with HTSeq
4. Identification of differentially expressed genes using DESeq2
5. Gene ontology and pathway analysis of differentially expressed genes using eggNOG-mapper

---

### Time-plan

| **Week** | **To be done**| **Estimated time** (including runtime) | To be done in parallel with: | Comments |
| ----------- | ----------- | ----------- |----------- |----------- |
| 13| Finish project plan | 6 h | - | - |
| | Plan and create directory structure | 4 h | Canu runs | - |
| | Start Canu runs| 40 h | Directory structure | Prepare for at least 1 failed run |
| 14 | Finish Canu runs if needed | ? | - | If not needed --> take a break (Easter)|
| 15 | Run Arrow | ? |Pre-pro Illumina  | OPTIONAL |
| | Run RepeatMasker on Canu data | ? | Pre-pro Illumina | No info about runtime in manual, do this early to avoid bottleneck |
| | Preprocessing of Illumina reads | 5 h (?)| RepeatMasker/Arrow runs | - |
| | BWA alignment | 8 h | - | Alignemnt of Illumina reads to PacBio --> BAM file | 
| 16 | Pilon | 1.5 h | - | Both Illumina and PacBio processes must be done before this |
| | QUAST - QC |  1 h | - | Have margin so that runs can be redone if results are bad |
| | Trinity | 7 h | - | Start run on 19/4 --> Must be done before BRAKER | 
| 17 | BRAKER runs | ? (10 h) | - | Run before end of 25/4 |
| | eggNOG-mapper -> Genome | ? | - | Planned to take all of 16/4 | 
| 18 | STAR alignment | 1 h | - | - |
| | HTseq and DESeq2 | ? | - | Unclear on time to finish, calculated to take all of 26/4
| | Pathway analysis | ? | - | eggNOG-mapper for pathway analysis |
| | Presentation | - | - | Prepare presentation if results are ready, otherwise there is time to spare | 
| 19 | Extra time | - | - |If plan needs to be skewed or steps added extra time exists |
| 20 | Deadline | - | - | Last day to hand in presentation 17/5 |


#### Potential Bottlenecks
* Step 2.1 of the draft genome assembly involving Canu is estimated to take ~17 hours. Making sure that the code for this step works before submitting the batch job is essential in order to not waste several days of working time.
* The other step that might take a lot of time if everything does not go smoothly is step step 1.1 of the transcriptomic analysis. It is estimated that Trinity will run for ~5.5 hours. For the same reasons to why running Canu can be problematic if the code does not work, Trinity can be a bottleneck too, as BRAKER cannot be run before Trinity is done.
 
---

### Sample types
| Data | Cultivar | Instrument| Tissue |
| ----------- | ----------- | ----------- |----------- |
| WGS | Musang King | PacBio RS II | Fruit stalk |
| WGS |Musang King | Illumina HiSeq 2500 | Fruit stalk |
| RNA-seq | Monthong | Illumina HiSeq 2500 | Aril |
| RNA-seq |Monthong |Illumina HiSeq 2500 | Aril |
| RNA-seq | Puang Manee |Illumina HiSeq 2500 | Aril |
| RNA-seq |Monthong |Illumina HiSeq 2500 | Aril |
| RNA-seq |Puang Manee |Illumina HiSeq 2500 | Aril |
| RNA-seq |Puang Manee |Illumina HiSeq 2500 | Aril |
| RNA-seq |Musang King |Illumina HiSeq 2500 | Aril |
| RNA-seq |Musang King |Illumina HiSeq 2500 | Stem |
| RNA-seq |Musang King |Illumina HiSeq 2500 | Leaf |
| RNA-seq |Musang King |Illumina HiSeq 2500 | Root |
| RNA-seq |Musang King |Illumina HiSeq 2500 | Aril |
| RNA-seq |Musang King |Illumina HiSeq 2500 | Aril |
 

---

### Data Management Plan

**1. Raw Data**
1. All raw data is stored on UPPMAX in the project folder, this data is never copied or edited.

**2. Results** (Output data from programs)
1. Figures are all stored in a separate folder
2. separate folder for all programs are created, named after the program.
3. Output files are stored on personal repository on UPPMAX in the format of YYYY-MM-DD-R(RunNumber)
4. If there are multiple files in the output instead of a file, there will be a folder named YYYY-MM-DD-RunNumber containing all the output from the run. 

**3. Code**
1. All code that has been run will be stored in folders named after the corresponding program

**4. Logs**
1. Log files from analysis steps

**5. Scratch**
1. Test files to be deleted later

---

### Deliverables:
Genome assembly:
* Draft genome assembly of the Durio zibethinus Musang King cultivar
* Structural and functional annotation of the genome assembly

Transcriptomic analysis:
* Transcriptome assembly and gene expression quantification data for different plant organs from two Durio zibethinus cultivars
* Differential expression analysis of genes in different plant organs from two Durio zibethinus cultivars

---

### Expected Outcomes:

* A high-quality draft genome assembly of the Durio zibethinus Musang King cultivar
* Insights into the genetic basis of phenotypic differences between different Durio zibethinus cultivars
* Identification of candidate genes involved in important agronomic traits in Durio zibethinus
