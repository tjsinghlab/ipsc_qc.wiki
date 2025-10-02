Welcome to the **iPSC QC Pipeline** wiki!
This pipeline processes raw bulk RNA sequencing data (FASTQ) using `fastqc`, STAR alignment, and RSEM. It performs germline variant calling with GATK, cancer mutation calling (COSMIC oncogenes), eSNPKaryotyping, mycoplasma detection, PACNet classification, and outlier assessment.

---

# Requirements

## Reference COSMIC Database Files (provided via `--cosmic_dir`, default: `./cosmic`)

**Must be provided by user:**

* `Cosmic_CancerGeneCensus_Tsv_v101_GRCh37.tar`
* `chr/` (dbSNP build 142 common SNP files in GTF format, one per chromosome)

## Reference Files (provided via `--ref_dir`, default: `./ref`)

* `genes.txt` (oncogene list for COSMIC analysis)

**If missing, these files will be auto-downloaded into `ref_dir`:**

* STAR and RSEM references (`star_index_oh75`, `rsem_reference`)
* Gencode annotations (`gencode.v39.GRCh38.genes.collapsed_only.gtf`)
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

* `fastq_dir/` → FASTQ files from bulk RNAseq run
* `--output_dir` → Path for pipeline results (default: `./outputs`)
* `--ref_dir` → Reference file directory (missing files are auto-downloaded)
* `--cosmic_dir` → COSMIC reference directory

## Additional Arguments

* `--project` → Name of project (appears in plots)

## Required Directories

| Argument       | Description                | Default           | Required |
| -------------- | -------------------------- | ----------------- | -------- |
| `--ref_dir`    | Reference directory        | `/refs`           | Yes      |
| `--fastq_dir`  | Input FASTQ directory      | `./fastq`         | Yes      |
| `--output_dir` | Output directory           | `./outputs`       | No       |
| `--cosmic_dir` | COSMIC reference directory | `cosmic`          | No       |
| `--project`    | Project name               | `default_project` | No       |

---

# Running the Pipeline

## Step 1: Download Required Files

### Cosmic_CancerGeneCensus_Tsv_v101_GRCh37.tar
Cosmic Database: user **must** create an account with COSMIC and request access, which can be done at ```https://cancer.sanger.ac.uk/cosmic/download/cosmic```

### chr/
Directory with dbSNP build 142 common SNP files (GTF format), one per chromosome. Human: X = 23, Y = 24. Source: UCSC Table Browser, snp142common table.

### genes.txt
File containing a list of oncogenes for assessment. Lives in this repo; download into your /ref dir (the one you provide to the --ref_dir argument), and add whichever genes you want analyzed against COSMIC.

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

* **X-axis:** Oncogenes
* **Y-axis:** Mutation frequency
* **Red dots:** Detected mutations in your sample
* **Interpretation:** High density = higher likelihood of oncogenic mutation burden.

### 2. **eSNPKaryotyping Plots**

* **Colored segments:** Copy number variations across chromosomes
* **Interpretation:** Deviations from diploid baseline suggest chromosomal gains/losses.

### 3. **PACNet Heatmap**

* **Rows:** Genes / features
* **Columns:** Reference vs. test samples
* **Color intensity:** Classification confidence
* **Interpretation:** Closer clustering with iPSC references = higher quality pluripotent state.

### 4. **Mycoplasma Detection Plot**

* **Bars:** Alignment fraction of reads mapping to mycoplasma genome
* **Interpretation:** A high proportion indicates contamination.

### 5. **Outlier Analysis**

* Produces PCA plots and distance matrices
* Outliers are flagged visually in scatterplots.

---

# Directory Structure (Repo)

```
src
  ├── basic_pipeline
       ├── docker_image_structure
       ├── docker-compose.yaml
       ├── Dockerfile_slim
       ├── modules
       │   ├── cancer_mutation_calling
       │   │   └── COSMIC_cancer_mutation_calling.r
       │   ├── eSNPKaryotyping
       │   │   └── run_eSNPKaryotyping.R
       │   ├── mycoplasma_detection
       │   │   └── detect_mycoplasma.sh
       │   ├── outlier_detection
       │   │   └── outlier_detection.R
       │   ├── PACNet
       │   │   └── run_pacnet.R
       │   └── preprocessing
       │       └── wdlplay
       │           ├── warp-pipelines
       │           │   ├── bulk_RNAseq_preprocess
       │           │   │   ├── RNAseq_pipeline_fastq.wdl
       │           │   │   └── ...
       │           │   └── GATK_variant_calling
       │           │       ├── gatk4-rna-best-practices.wdl
       │           │       └── ...
       ├── pipeline_runner.sh
       ├── ref_files
       │   └── genes.txt
       ├── report_builder.R
       └── tarballs
           └── CellNet_master.tar.gz
```