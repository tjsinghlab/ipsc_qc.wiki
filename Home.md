<html><head></head><body><h1>Home (Overview)</h1>
<p>Welcome to the <strong>iPSC QC Pipeline</strong> wiki!<br>
This pipeline processes raw bulk RNA sequencing data (FASTQ) using fastqc, STAR alignment, and RSEM. It performs germline variant calling with GATK, cancer mutation calling (using the COSMIC oncogene mutation database), eSNPKaryotyping, mycoplasma detection, PACNet classification, and outlier assessment.</p>

<hr>
<h1>Requirements</h1>
<h2>Reference COSMIC Database Files (provided via <code inline="">--cosmic_dir</code>, default: <code inline="">./cosmic</code>)</h2>
<p><strong>Must be provided by user:</strong></p>
<ul>
<li>
<p><code inline="">Cosmic_CancerGeneCensus_Tsv_v101_GRCh37.tar</code></p>
</li>
<li>
<p><code inline="">chr/</code> (dbSNP build 142 common SNP files in GTF format, one per chromosome)</p>
</li>
</ul>
<h2>Reference Files (provided via <code inline="">--ref_dir</code>, default: <code inline="">./ref</code>)</h2>
<ul>
<li>
<p><code inline="">genes.txt</code> (oncogene list for COSMIC analysis)</p>
</li>
</ul>
<p><strong>If missing, these files will be auto-downloaded into <code inline="">ref_dir</code>:</strong></p>
<ul>
<li>
<p>STAR and RSEM references (<code inline="">star_index_oh75</code>, <code inline="">rsem_reference</code>)</p>
</li>
<li>
<p>Gencode annotations (<code inline="">gencode.v39.GRCh38.genes.collapsed_only.gtf</code>)</p>
</li>
<li>
<p>Human reference FASTA + indices (<code inline="">Homo_sapiens_assembly38...</code>)</p>
</li>
<li>
<p>dbSNP VCF (<code inline="">Homo_sapiens_assembly38.dbsnp138.vcf</code>)</p>
</li>
<li>
<p>Known indels (<code inline="">Mills_and_1000G...</code>, <code inline="">known_indels.vcf.gz</code>)</p>
</li>
<li>
<p>GATK docker image (<code inline="">images/gatk_4.6.1.0.sif</code>)</p>
</li>
<li>
<p>Mycoplasma genome reference (<code inline="">GCF_000027325.1_ASM2732v1_genomic.fna.gz</code>)</p>
</li>
<li>
<p>PACNet training data (<code inline="">Hs_expTrain_Jun-20-2017.rda</code>, <code inline="">Hs_stTrain_Jun-20-2017.rda</code>)</p>
</li>
<li>
<p>NCBI GRCh38 reference genome (<code inline="">GCF_000001405.26_GRCh38_genomic.fna</code>)</p>
</li>
</ul>
<h2>Tools (must be installed by user)</h2>
<ul>
<li>
<p><code inline="">singularity</code></p>
</li>
<li>
<p><code inline="">parallel</code></p>
</li>
<li>
<p><code inline="">squashfuse</code></p>
</li>
</ul>
<hr>
<h1>Inputs</h1>
<h2>Input Directories</h2>
<ul>
<li>
<p><code inline="">fastq_dir/</code> → FASTQ files from bulk RNAseq run</p>
</li>
<li>
<p><code inline="">--output_dir</code> → Path for pipeline results (default: <code inline="">./outputs</code>)</p>
</li>
<li>
<p><code inline="">--ref_dir</code> → Reference file directory (missing files are auto-downloaded)</p>
</li>
<li>
<p><code inline="">--cosmic_dir</code> → COSMIC reference directory</p>
</li>
</ul>
<h2>Additional Arguments</h2>
<ul>
<li>
<p><code inline="">--project</code> → Name of project (appears in plots)</p>
</li>
</ul>
<h2>Required Directories</h2>

Argument | Description | Default | Required
-- | -- | -- | --
--ref_dir | Reference directory | /refs | Yes
--fastq_dir | Input FASTQ directory | ./fastq | Yes
--output_dir | Output directory | ./outputs | No
--cosmic_dir | COSMIC reference directory | cosmic | No
--project | Project name | default_project | No


<hr>
<h1>Running the Pipeline</h1>
<pre><code class="language-bash"># Download Docker image as Singularity image (HPC-compatible):
singularity pull ipsc_qc.sif docker://kjakubiak16/ipsc_qc:latest

# Run with Singularity:
singularity exec \
  -B ./path/to/fastqs:/data \
  -B ./path/to/ref_dir:/ref \
  -B ./path/to/COSMIC_DB:/cosmic \
  -B ./path/to/output_dir:/output \
  ipsc_qc.sif \
  /pipeline/pipeline_runner.sh \
    --fastq_dir /data \
    --output_dir /output \
    --ref_dir /ref \
    --cosmic_dir /cosmic
</code></pre>
<hr>
<h1>Outputs</h1>
<h2>Output Directory Structure</h2>
<pre><code>output_dir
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
</code></pre>
<hr>
<h1>Tutorial / Example Run</h1>
<p>This tutorial demonstrates running the pipeline on a <strong>small public test dataset</strong>.</p>
<h2>Step 1: Download Example FASTQ</h2>
<pre><code class="language-bash">mkdir test_data &amp;&amp; cd test_data
wget https://example.org/test_R1.fastq.gz
wget https://example.org/test_R2.fastq.gz
</code></pre>
<h2>Step 2: Run Pipeline</h2>
<pre><code class="language-bash">singularity exec \
  -B ./test_data:/data \
  -B ./ref:/ref \
  -B ./cosmic:/cosmic \
  -B ./outputs:/output \
  ipsc_qc.sif \
  /pipeline/pipeline_runner.sh \
    --fastq_dir /data \
    --output_dir /output/test_run \
    --ref_dir /ref \
    --cosmic_dir /cosmic \
    --project tutorial_demo
</code></pre>
<h2>Step 3: Check Logs</h2>
<pre><code class="language-bash">less outputs/test_run/logs/preprocessing_sample.log
</code></pre>
<h2>Step 4: Inspect Outputs</h2>
<ul>
<li>
<p><strong><code inline="">/outputs/test_run/sample_01/cosmic_calling/CancerMutationPlot.pdf</code></strong> → Mutation plot</p>
</li>
<li>
<p><strong><code inline="">/outputs/test_run/sample_01/mycoplasma/mycoplasma_alignment_summary.png</code></strong> → Mycoplasma contamination check</p>
</li>
<li>
<p><strong><code inline="">/outputs/test_run/pacnet/PACNet_heatmap.png</code></strong> → Classification heatmap</p>
</li>
</ul>
<hr>
<h1>Output Interpretation</h1>
<p>This section helps interpret key outputs:</p>
<h3>1. <strong>Cancer Mutation Plot (COSMIC)</strong></h3>
<ul>
<li>
<img width="1217" height="610" alt="Screenshot 2025-10-02 at 10 38 27 AM" src="https://github.com/user-attachments/assets/4eee8317-2c8d-452e-8add-9316501b3d14" />
<p><strong>X-axis:</strong> Oncogenes</p>
</li>
<li>
<p><strong>Y-axis:</strong> Mutation frequency</p>
</li>
<li>
<p><strong>Red dots:</strong> Detected mutations in your sample</p>
</li>
<li>
<p><strong>Interpretation:</strong> High density = higher likelihood of oncogenic mutation burden.</p>
</li>
</ul>
<h3>2. <strong>eSNPKaryotyping Plots</strong></h3>
<ul>
<li>
<img width="1145" height="634" alt="Screenshot 2025-10-02 at 10 34 21 AM" src="https://github.com/user-attachments/assets/81a3143b-2c29-4252-b75a-257da1012b7c" />
<p><strong>Colored segments:</strong> Copy number variations across chromosomes</p>
</li>
<li>
<p><strong>Interpretation:</strong> Deviations from diploid baseline suggest chromosomal gains/losses.</p>
</li>
</ul>
<h3>3. <strong>PACNet Heatmap</strong></h3>
<ul>
<li>
<img width="6000" height="1000" alt="PACNet_heatmap-8" src="https://github.com/user-attachments/assets/ce8c2eef-9894-4b87-981b-950140156252" />
<p><strong>Rows:</strong> Genes / features</p>
</li>
<li>
<p><strong>Columns:</strong> Reference vs. test samples</p>
</li>
<li>
<p><strong>Color intensity:</strong> Classification confidence</p>
</li>
<li>
<p><strong>Interpretation:</strong> Closer clustering with iPSC references = higher quality pluripotent state.</p>
</li>
</ul>
<h3>4. <strong>Mycoplasma Detection Plot</strong></h3>
<ul>
<li>
<img width="488" height="78" alt="Screenshot 2025-10-02 at 10 40 39 AM" src="https://github.com/user-attachments/assets/8195bfaf-a460-4fab-b0f8-605e2b97fc0d" />
<p><strong>Bars:</strong> Alignment fraction of reads mapping to mycoplasma genome</p>
</li>
<li>
<p><strong>Interpretation:</strong> A high proportion indicates contamination.</p>
</li>
</ul>
<h3>5. <strong>Outlier Analysis</strong></h3>
<ul>
<li>
<img width="760" height="582" alt="Screenshot 2025-10-02 at 10 42 11 AM" src="https://github.com/user-attachments/assets/bfde7e65-3904-4794-bd2b-749aeff2b40e" />
<p>Produces PCA plots and distance matrices</p>
</li>
<li>
<p>Outliers are flagged visually in scatterplots.</p>
</li>
</ul>
<hr>
<h1>Directory Structure (Repo)</h1>
<pre><code>src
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
</code></pre></body></html># Home (Overview)

Welcome to the **iPSC QC Pipeline** wiki!
This pipeline processes raw bulk RNA sequencing data (FASTQ) using `fastqc`, STAR alignment, and RSEM. It performs germline variant calling with GATK, cancer mutation calling (COSMIC oncogenes), eSNPKaryotyping, mycoplasma detection, PACNet classification, and outlier assessment.

**Quick Links:**

* [[Requirements](https://github.com/tjsinghlab/ipsc_qc/wiki/Home/c/Requirements)](Requirements)
* [[Inputs](https://github.com/tjsinghlab/ipsc_qc/wiki/Home/c/Inputs)](Inputs)
* [[Running the Pipeline](https://github.com/tjsinghlab/ipsc_qc/wiki/Home/c/Running-the-Pipeline)](Running-the-Pipeline)
* [[Outputs](https://github.com/tjsinghlab/ipsc_qc/wiki/Home/c/Outputs)](Outputs)
* [[Tutorial / Example Run](https://github.com/tjsinghlab/ipsc_qc/wiki/Home/c/Tutorial-Example-Run)](Tutorial-Example-Run)
* [[Output Interpretation](https://github.com/tjsinghlab/ipsc_qc/wiki/Home/c/Output-Interpretation)](Output-Interpretation)
* [[Directory Structure](https://github.com/tjsinghlab/ipsc_qc/wiki/Home/c/Directory-Structure)](Directory-Structure)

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

```bash
# Download Docker image as Singularity image (HPC-compatible):
singularity pull ipsc_qc.sif docker://kjakubiak16/ipsc_qc:latest

# Run with Singularity:
singularity exec \
  -B ./path/to/fastqs:/data \
  -B ./path/to/ref_dir:/ref \
  -B ./path/to/COSMIC_DB:/cosmic \
  -B ./path/to/output_dir:/output \
  ipsc_qc.sif \
  /pipeline/pipeline_runner.sh \
    --fastq_dir /data \
    --output_dir /output \
    --ref_dir /ref \
    --cosmic_dir /cosmic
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

# Tutorial / Example Run

This tutorial demonstrates running the pipeline on your dataset.

## Step 1: Download Required Files

### Cosmic_CancerGeneCensus_Tsv_v101_GRCh37.tar
Cosmic Database: user **must** create an account with COSMIC and request access, which can be done at ```https://cancer.sanger.ac.uk/cosmic/download/cosmic```

### chr/
Directory with dbSNP build 142 common SNP files (GTF format), one per chromosome. Human: X = 23, Y = 24. Source: UCSC Table Browser, snp142common table.

### genes.txt
File containing a list of oncogenes for assessment. Lives in this repo; download into your /ref dir (the one you provide to the --ref_dir argument), and add whichever genes you want analyzed against COSMIC.

## Step 2: Run Pipeline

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

## Step 3: Check Logs

```bash
less outputs/logs/preprocessing_sample.log
```

## Step 4: Inspect Outputs

* **`/outputs/test_run/sample_01/cosmic_calling/CancerMutationPlot.pdf`** → Mutation plot
* **`/outputs/test_run/sample_01/mycoplasma/mycoplasma_alignment_summary.png`** → Mycoplasma contamination check
* **`/outputs/test_run/pacnet/PACNet_heatmap.png`** → Classification heatmap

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