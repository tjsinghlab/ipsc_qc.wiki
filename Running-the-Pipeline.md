**iPSC QC Pipeline wiki**
This pipeline processes raw bulk RNA sequencing data (FASTQ) using `fastqc`, STAR alignment, and RSEM. It performs germline variant calling with GATK, cancer mutation calling (COSMIC oncogenes), eSNPKaryotyping, mycoplasma detection, PACNet classification, and outlier assessment.

---

# Requirements

## Reference COSMIC Database Files (provided via `--cosmic_dir`, default: `./cosmic`)

**Must be provided by user:**

* `Cosmic_CancerGeneCensus_Tsv_v101_GRCh37.tar`
Cosmic Database: user **must** create an account with COSMIC and request access, which can be done at ```https://cancer.sanger.ac.uk/cosmic/download/cosmic```

## Reference Files (provided via `--ref_dir`, default: `./ref`)

**Must be provided by user:**

* `chr/` (Directory with dbSNP build 142 common SNP files (GTF format), one per chromosome. Human: X = 23, Y = 24. Source: [UCSC Table Browser] (https://genome.ucsc.edu/cgi-bin/hgTables), snp142common table.) 
<img width="786" height="119" alt="image" src="https://github.com/user-attachments/assets/1cacaa6a-783c-48a5-9248-8e3d08c76810" />


* `genes.txt` (File containing a list of oncogenes for assessment. Lives in this repo; download into your /ref dir, and add whichever oncogenes you want analyzed against COSMIC.)

* GTEX References (`Homo_sapiens_assembly38_noALT_noHLA_noDecoy.fasta`, `Homo_sapiens_assembly38_noALT_noHLA_noDecoy.fasta.fai`, `Homo_sapiens_assembly38_noALT_noHLA_noDecoy.dict`, `gencode.v39.GRCh38.genes.collapsed_only` (requester pays enabled; cannot be universally downloaded within pipeline))
Use the following code, and specify requester pays bucket (replace [PROJECT_ID] with your bucket):
```
gsutil -m -u [PROJECT_ID] cp \
  "gs://gtex-resources/references/Homo_sapiens_assembly38_noALT_noHLA_noDecoy.dict" \
  "gs://gtex-resources/references/Homo_sapiens_assembly38_noALT_noHLA_noDecoy.fasta" \
  "gs://gtex-resources/references/Homo_sapiens_assembly38_noALT_noHLA_noDecoy.fasta.fai" \
  "gs://gtex-resources/GENCODE/gencode.v39.GRCh38.genes.collapsed_only.gtf" \
"gs://gtex-resources/GENCODE/gencode.v39.GRCh38.genes.collapsed_only.gtf"
  ./ref
```

**If missing, the following files will be auto-downloaded into `ref_dir`:**

* STAR and RSEM references (`star_index_oh75`, `rsem_reference`)
* Human reference FASTA + indices (`Homo_sapiens_assembly38...`)
* dbSNP VCF (`Homo_sapiens_assembly38.dbsnp138.vcf`)
* Known indels (`Mills_and_1000G...`, `known_indels.vcf.gz`)
* GATK docker image (`images/gatk_4.6.1.0.sif`)
* Mycoplasma genome reference (`GCF_000027325.1_ASM2732v1_genomic.fna.gz`)
* PACNet training data (`Hs_expTrain_Jun-20-2017.rda`, `Hs_stTrain_Jun-20-2017.rda`)
* NCBI GRCh38 reference genome (`GCF_000001405.26_GRCh38_genomic.fna`)

## Tools (must be installed by user)

* `singularity`
* `parallel`
* `squashfuse`

---

# Inputs

## Input Directories

| Argument       | Description                | Default           | Required |
| -------------- | -------------------------- | ----------------- | -------- |
| `--ref_dir`    | Reference directory        | `/refs`           | Yes      |
| `--fastq_dir`  | Input FASTQ directory      | `./fastq`         | Yes      |
| `--output_dir` | Output directory           | `./outputs`       | No       |
| `--cosmic_dir` | COSMIC reference directory | `./cosmic`        | No       |
| `--project`    | Project name               | `default_project` | No       |

---

# Running the Pipeline

## Step 1: Download Required Files

### ./cosmic/Cosmic_CancerGeneCensus_Tsv_v101_GRCh37.tar
Cosmic Database: user **must** create an account with COSMIC and request access, which can be done at ```https://cancer.sanger.ac.uk/cosmic/download/cosmic```

### ./ref/chr/
Directory with dbSNP build 142 common SNP files (GTF format), one per chromosome. Human: X = 23, Y = 24. Source: UCSC Table Browser, snp142common table.

### ./ref/genes.txt
File containing a list of oncogenes for assessment. Lives in this repo; download into your /ref dir, and add whichever oncogenes you want analyzed against COSMIC.

### GTEX Reference Files
Use the following code, and specify requester pays bucket (replace [PROJECT_ID] with your bucket):
```
gsutil -m -u [PROJECT_ID] cp \
  "gs://gtex-resources/references/Homo_sapiens_assembly38_noALT_noHLA_noDecoy.dict" \
  "gs://gtex-resources/references/Homo_sapiens_assembly38_noALT_noHLA_noDecoy.fasta" \
  "gs://gtex-resources/references/Homo_sapiens_assembly38_noALT_noHLA_noDecoy.fasta.fai" \
  "gs://gtex-resources/GENCODE/gencode.v39.GRCh38.genes.collapsed_only.gtf" \
"gs://gtex-resources/GENCODE/gencode.v39.GRCh38.genes.collapsed_only.gtf"
  ./ref
```

## Step 2: Download iPSC QC Image as Singularity image (HPC-compatible)
```singularity pull ipsc_qc.sif docker://kjakubiak16/ipsc_qc:latest```

## Step 3: Run Pipeline

```bash
singularity exec \
  -B ./path/to/fastq_directory:/data \ # bind directory containing bulk RNAseq fastq.gz files
  -B ./path/to/ref_dir:/ref \ # bind directory containing reference files
  -B ./path/to/cosmic_files:/cosmic \ # bind directory containing COSMIC database downloads
  -B ./path/to/outputs:/output \ # bind directory where pipeline outputs will go
  ipsc_qc.sif \ # singularity image
  /pipeline/pipeline_runner.sh \ # pipeline runner command
    --fastq_dir /data \ # pass bound fastq directory
    --output_dir /output\ # pass bound output directory
    --ref_dir /ref \ # pass bound reference directory
    --cosmic_dir /cosmic \ # pass bound COSMIC directory
    --project project_name # pass project name (optional)
```

---

# Outputs

## Output Directory Structure

```
output_dir
  ├── logs
  │    ├── ekaryo_sample_01.log
  │    ├── cancer_mutation_mapping_sample_01.log
  │    ├── html_summary_sample_01.log
  │    └── ...
  ├── pacnet
  │    ├── PACNet_heatmap.png
  │    ├── classification_scores.csv
  │    └── ...
  ├── outlier_analysis
  ├── sample_01
  │    ├── mycoplasma
  │    │   ├── mycoplasma_alignment_summary.png
  │    │   ├── sample_01_sorted.bam
  │    │   └── ...
  │    ├── eSNPKaryotyping
  │    │   ├── sample_01_PlotGenome.png
  │    │   └── sample_01_variantTable.csv
  │    ├── cosmic_calling
  │    │   ├── CancerMutationPlot.pdf
  │    │   └── sample_01_CancerMutations.tsv
  │    ├── variant_calling
  │    │   ├── star_out/
  │    │   ├── RSEM_outputs/
  │    │   ├── QC_outputs/
  │    │   └── Mark_duplicates_outputs/
  │    └── preprocessing
  └── sample_02
```

---

# Output Interpretation

This section helps interpret key outputs:

### 1. **Cancer Mutation Plot (COSMIC)**

<img width="1217" height="610" alt="Screenshot 2025-10-02 at 10 38 27 AM" src="https://github.com/user-attachments/assets/be6301f0-d99e-482c-825d-8b19d0187b46" />

* **X-axis:** Oncogenes
* **Y-axis:** Mutation frequency
* **Red dots:** Detected mutations in your sample
* **Interpretation:** High density = higher likelihood of oncogenic mutation burden.

### 2. **eSNPKaryotyping Plot**

<img width="1145" height="634" alt="Screenshot 2025-10-02 at 10 34 21 AM" src="https://github.com/user-attachments/assets/3df1d16f-3c74-4773-b751-779b5d88725f" />

* **Colored segments:** Copy number variations across chromosomes
* **Interpretation:** Deviations from diploid baseline suggest chromosomal gains/losses.

### 3. **PACNet Heatmap**

<img width="6000" height="500" alt="PACNet_heatmap-8" src="https://github.com/user-attachments/assets/13347bf2-b899-4625-9fa3-47b28321fbc5" />

* **Rows:** Genes / features
* **Columns:** Reference vs. test samples
* **Color intensity:** Classification confidence
* **Interpretation:** Closer clustering with iPSC references = higher quality pluripotent state.

### 4. **Mycoplasma Detection Plot**

<img width="488" height="78" alt="Screenshot 2025-10-02 at 10 40 39 AM" src="https://github.com/user-attachments/assets/6560bee9-0434-4dbb-9c35-16b7feb4947b" />

* **Bars:** Alignment fraction of reads mapping to mycoplasma genome
* **Interpretation:** A high proportion indicates contamination.

### 5. **Outlier Analysis**

<img width="760" height="582" alt="Screenshot 2025-10-02 at 10 42 11 AM" src="https://github.com/user-attachments/assets/5ce3bd67-b331-4cd4-a392-dfc235e0f155" />

* Produces PCA plots and distance matrices
* Outliers are flagged visually in scatterplots.

---