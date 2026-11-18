Welcome to the EPP622_2026_SNPcalling wiki!
# Lab Notebook Wiki — Template


Your Name: Lark Trott

Server: Sphinx 

Repository URL: https://github.com/ltrott3-braconidae/EPP622_2026_SNPcalling

## Setup

Create directory and symbolically link provided files.
ended up just copying them because that is my preference.

```bash
mkdir test_2
mkdir ref_thing | cp -r /lustre/isaac24/proj/UTK0505/test2/ref ./ref_thing
mkdir test_reads | cp -r /lustre/isaac24/proj/UTK0505/test2/reads ./test_reads
cp /lustre/isaac24/proj/UTK0505/test2/check/*py /lustre/isaac24/proj/UTK0505/test2/check/*vcf .
```


## Step 1: Quality Control (FastQC + MultiQC)

### Commands

Used `which` to find fastqc? 
Made separate directories for organizational purposes
fastqc for checking quality? 
mutliqc for report, also made output directory for organization

```
conda activate snps
mkdir step_1
which fastqc  /lustre/isaac24/scratch/ltrott3/miniconda3/envs/snps/bin/fastqc
mkdir fastreads
fastqc ../test_reads/reads/*gz -o fastreads/
multiqc . -o multireads

```

MultiQC gives a rounded number for total reads and does not report total bases per sample. To find out those numbers use this:

```
for f in *.fastq.gz; do
  echo -ne "$f\t"
  zcat "$f" | awk 'NR%4==2{r++; b+=length($0)} END{printf "%d\t%d\t%.1f\n", r, b, b/r}'
done | column -t
```

This gives the total reads, then the total bases, then the average read length for each file.

### Results

MultiQC report path and name: `/lustre/isaac24/proj/UTK0505/ltrott/test_2/step_1/fastreads/multireads/multiqc_report.html`

One sample has adapter and polyG issues, one sample has low quality, one sample has low coverage, and one is problem free. Label each sample below with its quality issues.
For each sample, report R1 + R2.

secure copy to Downloads directory on laptop:
```
scp ltrott3@login.isaac.utk.edu:/lustre/isaac24/proj/UTK0505/ltrott/test_2/step_1/fastreads/multiqc_report.html -j ./Downloads
```

| Sample | Total reads | Total bases | Quality issues? |
| --- | --- | --- | --- |
| A | 1609300 | 241395000 | Good? |
| B | 321860| 48279000 | Low Coverage |
| C | 1609300 | 241395000 | Adapter Issues |
| D | 1609300 | 241395000 | Low Quality Score |

## Step 2: Read Trimming and Filtering (fastp)

WARNING: Because these reads are simulated, fastp fails to identify that they need poly-G tail trimming. Turn that on with a flag.

ADVICE: Its easier to compare the reads pre and post trimming if you run multiqc on the results of fastqc of the trimmed files (and do not use the .json files from fastp).

### Commands

Comments
Nano'd a thing I named snips.sh to run all samples thru fastp- the output *.3.* is because it took me 3 tries to get it right with the polyg trimming. 

```
for R1 in *R*.fastq.gz
do
    basename=$(echo "$R1" | sed 's/_R1.fastq.gz//')
    echo $R1
    echo $basename


    fastp   --in1 ${basename}_R1.fastq.gz \
        --out1 ${basename}_R1.trimmed.fastq.gz \
        --in2 ${basename}_R2.fastq.gz \
        --out2 ${basename}_R2.trimmed.fastq.gz \
        --detect_adapter_for_pe \
        --thread 2 \
        --json ${basename}.3.fastp.json \
        --html ${basename}.3.fastp.html \
        --trim_poly_g
done

scp ltrott3@login.isaac.utk.edu:/lustre/isaac24/proj/UTK0505/ltrott/test_2/test_reads/reads/*3.fastp.html ./Downloads

```

MultiQC gives a rounded number for total reads and does not report total bases per sample. To find out those numbers use this:

```
for f in *.fastq.gz; do
  echo -ne "$f\t"
  zcat "$f" | awk 'NR%4==2{r++; b+=length($0)} END{printf "%d\t%d\t%.1f\n", r, b, b/r}'
done | column -t
```

This gives the total reads, then the total bases, then the average read length for each file.

### Results
Sample_A_R1.fastq.gz          804650  120697500  150.0
Sample_A_R1.trimmed.fastq.gz  804650  120685966  150.0
Sample_A_R2.fastq.gz          804650  120697500  150.0
Sample_A_R2.trimmed.fastq.gz  804650  120685945  150.0
Sample_B_R1.fastq.gz          160930  24139500   150.0
Sample_B_R1.trimmed.fastq.gz  160930  24138101   150.0
Sample_B_R2.fastq.gz          160930  24139500   150.0
Sample_B_R2.trimmed.fastq.gz  160930  24138092   150.0
Sample_C_R1.fastq.gz          804650  120697500  150.0
Sample_C_R1.trimmed.fastq.gz  788629  99262858   125.9
Sample_C_R2.fastq.gz          804650  120697500  150.0
Sample_C_R2.trimmed.fastq.gz  788629  99240549   125.8
Sample_D_R1.fastq.gz          804650  120697500  150.0
Sample_D_R1.trimmed.fastq.gz  804650  120667096  150.0
Sample_D_R2.fastq.gz          804650  120697500  150.0
Sample_D_R2.trimmed.fastq.gz  804650  120667024  150.0

MultiQC report path and name: `/lustre/isaac24/proj/UTK0505/ltrott/test_2/test_reads/reads/trimreads/multiqc_report.html`
My directories are a mess 

| Sample | Reads before | Reads after | Mean length before | Mean length after |
| --- | --- | --- | --- | --- |
| A | 1.6m | 1.6m | 150 | 150|
| B | 0.4m | 0.3m | 150| 150 |
| C | 1.6m | 1.6m | 150| 125.8 |
| D | 1.6m | 1.6m | 150| 150 |

wait not sure if I was supposed to add together the mean lengths?? 
## Step 3: Alignment (bwa-mem2 + samtools)

### Commands
made new directory 3_step, copied *trimmed.* files from test_2/test_reads/reads to 3_step dir to try to make this easier and so I dont need a huge directory chain to grab? 

Nano'd two different .sh: sambam.sh & samthing.sh. Based on code used in course, I think it worked?? 
```
mkdir 3_step
cp *trimmed.* ../../3_step
nano sambam
  
for R1 in *_R1.trimmed.fastq.gz
do
   
    SAMPLE="${R1##*/}"
    SAMPLE="${SAMPLE%_R1.trimmed.fastq.gz}"

    echo "$SAMPLE"

    bwa-mem2 mem \
        /lustre/isaac24/proj/UTK0505/test2/ref/*fa -t 2 \
        "$R1" \
        ${SAMPLE}_R2.trimmed.fastq.gz \
      | samtools sort \
        -@ 2 \
        -o "${SAMPLE}.sorted.bam" \
        -

    samtools index "${SAMPLE}.sorted.bam"
done

nano samthing.sh
    for bamfile in *bam
do
        SAMPLE=${bamfile%.sorted.bam}
        echo $SAMPLE

        samtools stats -@ 2 $bamfile > $SAMPLE.stats.txt
        samtools flagstat -@ 2 $bamfile > $SAMPLE.flagstat.txt
        samtools coverage $bamfile > $SAMPLE.coverage.txt

done

multiqc .

scp ltrott3@login.isaac.utk.edu:/lustre/isaac24/proj/UTK0505/ltrott/test_2/3_step/multiqc_report.html ./Downloads

```


### Results

MultiQC report path and name: `/lustre/isaac24/proj/UTK0505/ltrott/test_2/3_step/multiqc_report.html`

| Sample | % mapped | % properly paired | Mean depth |
| --- | --- | --- | --- |
| A | 100%| 100% | 20.0x |
| B | 100% | 100% | 4.0x |
| C | 100% | 100% | 16.4x |
| D | 100% | 100% | 19.1x |

## Step 4: Variant Calling (bcftools mpileup + call)

### Commands

Usual steps- make new directory for myself, copy over needed files from previous steps directory (symbolic links havent been working for me on my laptop) and then nano'd a couple .sh. Little confused but still seems to work. Not sure what to same file hence "sac.thing*" lol. Bcftools stats command to check out variants I think, I was looking at bcftools online and thought maybe itd be worth checking out the stats command.

```
mkdir 4_step
cd ../3_step
cp *sorted.bam* ../4_step
nano bcmile.sh 
    bcftools mpileup \
  -f /lustre/isaac24/proj/UTK0505/test2/ref/*fa \
  -a AD,ADF,ADR,DP,SP \
  -q 5 \
  -d 250 \
  -Ou \
  -o sac.thing.pileup.bcf \
  *.sorted.bam

nano call.sh
    bcftools call \
  -m \
  -v \
  -Ob \
  -o sac.thing.raw.bcf \
  sac.thing.pileup.bcf

bcftools stats sac.thing.raw.bcf > sac.thing.raw.stats.txt

```

### Results

bcftools stats report path and name: `/lustre/isaac24/proj/UTK0505/ltrott/test_2/4_step/sac.thing.raw.stats.txt`

## Step 5: Filtering (bcftools filter)

### Commands

I am going to try a gentle filtering and more stringent filtering. (WARNING: These are different filters than what we have seen in class.)

Gentle: exclude variants with a QUAL less than 20 or less than 5 total read depth across all samples.

Stringent: exclude variants with a QUAL less than 30 or less than 10 total read depth across all samples or a site level mapping quality (root mean square) of less than 40

```bash
#filtering gentle: 
bcftools filter -s LowQual -e 'QUAL<20 || INFO/DP<5' sac.thing.raw.bcf -O z -o soft_filt.bcf.gz
#filtering stringent: 
bcftools filter -e 'QUAL<30 || DP<10 || MQ<40' soft_filt.bcf.gz -O z -o hard_filt.bcf.gz

#Viewing? 
bcftools stats hard_filt.bcf.gz | less -S
bcftools stats soft_filt.bcf.gz | less -S

```
I also gunzip -k these (-k flag to keep originals) bcause I wasnt sure abt whether or not I should? But doesnt seem like it matters wit the -O? 

```bash
# Okay I'm trying to compare all of these together with the help of the internet: bcftools stats -S soft_filt.bcf hard_filt.bcf.gz > compare.stats
#didnt make the index I wanted, but it made a directory called /comparison_plots that has some stuff in it?
#decided grep would be easier, I kept messing around with code and got mixed up
cd ../ 5_step 
grep -E "^SN" raw.stats soft.stats hard.stats
#output: 
raw.stats:SN	0	number of samples:	4
raw.stats:SN	0	number of records:	4920
raw.stats:SN	0	number of no-ALTs:	0
raw.stats:SN	0	number of SNPs:	4920
raw.stats:SN	0	number of MNPs:	0
raw.stats:SN	0	number of indels:	0
raw.stats:SN	0	number of others:	0
raw.stats:SN	0	number of multiallelic sites:	0
raw.stats:SN	0	number of multiallelic SNP sites:	0
soft.stats:SN	0	number of samples:	4
soft.stats:SN	0	number of records:	4920
soft.stats:SN	0	number of no-ALTs:	0
soft.stats:SN	0	number of SNPs:	4920
soft.stats:SN	0	number of MNPs:	0
soft.stats:SN	0	number of indels:	0
soft.stats:SN	0	number of others:	0
soft.stats:SN	0	number of multiallelic sites:	0
soft.stats:SN	0	number of multiallelic SNP sites:	0
hard.stats:SN	0	number of samples:	4
hard.stats:SN	0	number of records:	4774
hard.stats:SN	0	number of no-ALTs:	0
hard.stats:SN	0	number of SNPs:	4774
hard.stats:SN	0	number of MNPs:	0
hard.stats:SN	0	number of indels:	0
hard.stats:SN	0	number of others:	0
hard.stats:SN	0	number of multiallelic sites:	0
hard.stats:SN	0	number of multiallelic SNP sites:	0
```

### Results

bcftools stats report path and name for gentle filtering: `/lustre/isaac24/proj/UTK0505/ltrott/test_2/5_step/soft.stats`

bcftools stats report path and name: for stringent filtering: `/lustre/isaac24/proj/UTK0505/ltrott/test_2/5_step/hard.stats`

| VCF | number of SNPs |
| --- | --- |
| raw | 4920|
| gentle | 4920|
| stringent | 4774 |

I filtered the gentle stuff again but it comes up with the same results!

## Step 6: Evaluation Against the Truth Set

### Commands

Link to the provided evaluate_snps_v4.py and truth_snps.vcf. Find the precision, recall and F1 for gently filtered and stringently filtered SNP sets.

```
python3 evaluate_snps_v4.py  --truth truth_snps.vcf --calls hard_filt.bcf.gz  --all-samples --tag strict --outdir outdir
python3 evaluate_snps_v4.py  --truth truth_snps.vcf --calls soft_filt.bcf.gz  --all-samples --tag soft --outdir outdir
# file conversion thanks to Zane
bcftools view sac.raw.thing.bcf -O v -o raw.sac.vcf
python3 evaluate_snps_v4.py  --truth truth_snps.vcf --calls raw.sac.vcf  --all-samples --tag raw --outdir outdir
```

## Directory structure

From `test_2` that holds all my analysis, here is the directory structure (paste the output of: `tree .`):

```
#output of tree command:
(snps) [ltrott3@sphinx test_2]$ tree
.
├── 3_step
│   ├── multiqc_data
│   │   ├── llms-full.txt
│   │   ├── multiqc_citations.txt
│   │   ├── multiqc_data.json
│   │   ├── multiqc_general_stats.txt
│   │   ├── multiqc.log
│   │   ├── multiqc.parquet
│   │   ├── multiqc_samtools_coverage.txt
│   │   ├── multiqc_samtools_flagstat.txt
│   │   ├── multiqc_samtools_stats.txt
│   │   ├── multiqc_software_versions.txt
│   │   ├── multiqc_sources.txt
│   │   ├── samtools_alignment_plot.txt
│   │   ├── samtools-coverage_Bases.txt
│   │   ├── samtools-coverage_BQ.txt
│   │   ├── samtools-coverage_Coverage.txt
│   │   ├── samtools-coverage_Mean_depth.txt
│   │   ├── samtools-coverage_MQ.txt
│   │   ├── samtools-coverage_Reads.txt
│   │   ├── samtools-coverage-table.txt
│   │   ├── samtools-flagstat-pct-table.txt
│   │   ├── samtools-flagstat-table.txt
│   │   ├── samtools_insert_size.txt
│   │   └── samtools-stats-dp.txt
│   ├── multiqc_report3.html
│   ├── multiqc_report.html
│   ├── sambam.sh
│   ├── Sample_A.coverage.txt
│   ├── Sample_A.flagstat.txt
│   ├── Sample_A_R1.trimmed.fastq.gz
│   ├── Sample_A_R2.trimmed.fastq.gz
│   ├── Sample_A.sorted.bam
│   ├── Sample_A.sorted.bam.bai
│   ├── Sample_A.stats.txt
│   ├── Sample_B.coverage.txt
│   ├── Sample_B.flagstat.txt
│   ├── Sample_B_R1.trimmed.fastq.gz
│   ├── Sample_B_R2.trimmed.fastq.gz
│   ├── Sample_B.sorted.bam
│   ├── Sample_B.sorted.bam.bai
│   ├── Sample_B.stats.txt
│   ├── Sample_C.coverage.txt
│   ├── Sample_C.flagstat.txt
│   ├── Sample_C_R1.trimmed.fastq.gz
│   ├── Sample_C_R2.trimmed.fastq.gz
│   ├── Sample_C.sorted.bam
│   ├── Sample_C.sorted.bam.bai
│   ├── Sample_C.stats.txt
│   ├── Sample_D.coverage.txt
│   ├── Sample_D.flagstat.txt
│   ├── Sample_D_R1.trimmed.fastq.gz
│   ├── Sample_D_R2.trimmed.fastq.gz
│   ├── Sample_D.sorted.bam
│   ├── Sample_D.sorted.bam.bai
│   ├── Sample_D.stats.txt
│   └── samthing.sh
├── 4_step
│   ├── 5_step
│   ├── bam_listS4.txt
│   ├── bcmile.sh
│   ├── call.sh
│   ├── multiqc_data
│   │   ├── bcftools_stats_indel-lengths.txt
│   │   ├── bcftools-stats-subtypes.txt
│   │   ├── bcftools_stats_variant_depths.txt
│   │   ├── bcftools_stats_vqc_Count_Indels.txt
│   │   ├── bcftools_stats_vqc_Count_SNP.txt
│   │   ├── bcftools_stats_vqc_Count_Transitions.txt
│   │   ├── bcftools_stats_vqc_Count_Transversions.txt
│   │   ├── llms-full.txt
│   │   ├── multiqc_bcftools_stats.txt
│   │   ├── multiqc_citations.txt
│   │   ├── multiqc_data.json
│   │   ├── multiqc_general_stats.txt
│   │   ├── multiqc.log
│   │   ├── multiqc.parquet
│   │   ├── multiqc_software_versions.txt
│   │   └── multiqc_sources.txt
│   ├── multiqc_report4.html
│   ├── sac.thing.pileup.bcf
│   ├── sac.thing.raw.bcf
│   ├── sac.thing.raw.stats.txt
│   ├── Sample_A.sorted.bam
│   ├── Sample_A.sorted.bam.bai
│   ├── Sample_B.sorted.bam
│   ├── Sample_B.sorted.bam.bai
│   ├── Sample_C.sorted.bam
│   ├── Sample_C.sorted.bam.bai
│   ├── Sample_D.sorted.bam
│   └── Sample_D.sorted.bam.bai
├── 5_step
│   ├── compare.stats
│   ├── comparison_plots
│   │   ├── counts_by_af.indels.dat
│   │   ├── counts_by_af.snps.dat
│   │   ├── depth.0.dat
│   │   ├── plot.py
│   │   ├── plot-vcfstats.log
│   │   ├── tstv_by_af.0.dat
│   │   └── tstv_by_qual.0.dat
│   ├── gentle_filtered.bcf
│   ├── hard_filt.bcf
│   ├── hard_filt.bcf.gz
│   ├── hard.stats
│   ├── merge.chk
│   ├── raw.stats
│   ├── sac.thing.raw.bcf
│   ├── soft_filt.bcf
│   ├── soft_filt.bcf.gz
│   └── soft.stats
├── 6_step
│   ├── evaluate_snps_v4.py
│   ├── hard_filt.bcf.gz
│   ├── hard.stats
│   ├── outdir
│   │   ├── Sample_A_soft_false_negatives.tsv
│   │   ├── Sample_A_soft_false_positives.tsv
│   │   ├── Sample_A_soft_genotype_confusion.tsv
│   │   ├── Sample_A_strict_false_negatives.tsv
│   │   ├── Sample_A_strict_false_positives.tsv
│   │   ├── Sample_A_strict_genotype_confusion.tsv
│   │   ├── Sample_B_soft_false_negatives.tsv
│   │   ├── Sample_B_soft_false_positives.tsv
│   │   ├── Sample_B_soft_genotype_confusion.tsv
│   │   ├── Sample_B_strict_false_negatives.tsv
│   │   ├── Sample_B_strict_false_positives.tsv
│   │   ├── Sample_B_strict_genotype_confusion.tsv
│   │   ├── Sample_C_soft_false_negatives.tsv
│   │   ├── Sample_C_soft_false_positives.tsv
│   │   ├── Sample_C_soft_genotype_confusion.tsv
│   │   ├── Sample_C_strict_false_negatives.tsv
│   │   ├── Sample_C_strict_false_positives.tsv
│   │   ├── Sample_C_strict_genotype_confusion.tsv
│   │   ├── Sample_D_soft_false_negatives.tsv
│   │   ├── Sample_D_soft_false_positives.tsv
│   │   ├── Sample_D_soft_genotype_confusion.tsv
│   │   ├── Sample_D_strict_false_negatives.tsv
│   │   ├── Sample_D_strict_false_positives.tsv
│   │   ├── Sample_D_strict_genotype_confusion.tsv
│   │   └── summary_all_runs.tsv
│   ├── raw.stats
│   ├── sac.thing.raw.bcf
│   ├── soft_filt.bcf.gz
│   ├── soft.stats
│   ├── truth_snps.vcf
│   └── truththing.py
├── evaluate_snps_v4.py
├── ref_thing
│   └── ref
│       ├── sacCer3.fa
│       ├── sacCer3.fa.0123
│       ├── sacCer3.fa.amb
│       ├── sacCer3.fa.ann
│       ├── sacCer3.fa.bwt.2bit.64
│       ├── sacCer3.fa.fai
│       └── sacCer3.fa.pac
├── step_1
│   └── fastreads
│       ├── loopthing.py
│       ├── multiqc_report.html
│       ├── multireads
│       │   ├── multiqc_data
│       │   │   ├── fastqc_adapter_content_plot.txt
│       │   │   ├── fastqc_overrepresented_sequences_plot.txt
│       │   │   ├── fastqc_per_base_n_content_plot.txt
│       │   │   ├── fastqc_per_base_sequence_quality_plot.txt
│       │   │   ├── fastqc_per_sequence_gc_content_plot_Counts.txt
│       │   │   ├── fastqc_per_sequence_gc_content_plot_Percentages.txt
│       │   │   ├── fastqc_per_sequence_quality_scores_plot.txt
│       │   │   ├── fastqc_sequence_counts_plot.txt
│       │   │   ├── fastqc_sequence_duplication_levels_plot.txt
│       │   │   ├── fastqc-status-check-heatmap.txt
│       │   │   ├── fastqc_top_overrepresented_sequences_table.txt
│       │   │   ├── llms-full.txt
│       │   │   ├── multiqc_citations.txt
│       │   │   ├── multiqc_data.json
│       │   │   ├── multiqc_fastqc.txt
│       │   │   ├── multiqc_general_stats.txt
│       │   │   ├── multiqc.log
│       │   │   ├── multiqc.parquet
│       │   │   ├── multiqc_software_versions.txt
│       │   │   └── multiqc_sources.txt
│       │   └── multiqc_report.html
│       ├── Sample_A_R1_fastqc.html
│       ├── Sample_A_R1_fastqc.zip
│       ├── Sample_A_R2_fastqc.html
│       ├── Sample_A_R2_fastqc.zip
│       ├── Sample_B_R1_fastqc.html
│       ├── Sample_B_R1_fastqc.zip
│       ├── Sample_B_R2_fastqc.html
│       ├── Sample_B_R2_fastqc.zip
│       ├── Sample_C_R1_fastqc.html
│       ├── Sample_C_R1_fastqc.zip
│       ├── Sample_C_R2_fastqc.html
│       ├── Sample_C_R2_fastqc.zip
│       ├── Sample_D_R1_fastqc.html
│       ├── Sample_D_R1_fastqc.zip
│       ├── Sample_D_R2_fastqc.html
│       └── Sample_D_R2_fastqc.zip
├── step_2
├── test_reads
│   └── reads
│       ├── Sample_A.3.fastp.html
│       ├── Sample_A.3.fastp.json
│       ├── Sample_A_R1.fastq.gz
│       ├── Sample_A_R1.trimmed.fastq.gz
│       ├── Sample_A_R2.fastq.gz
│       ├── Sample_A_R2.trimmed.fastq.gz
│       ├── Sample_B.3.fastp.html
│       ├── Sample_B.3.fastp.json
│       ├── Sample_B_R1.fastq.gz
│       ├── Sample_B_R1.trimmed.fastq.gz
│       ├── Sample_B_R2.fastq.gz
│       ├── Sample_B_R2.trimmed.fastq.gz
│       ├── Sample_C.3.fastp.html
│       ├── Sample_C.3.fastp.json
│       ├── Sample_C_R1.fastq.gz
│       ├── Sample_C_R1.trimmed.fastq.gz
│       ├── Sample_C_R2.fastq.gz
│       ├── Sample_C_R2.trimmed.fastq.gz
│       ├── Sample_D.3.fastp.html
│       ├── Sample_D.3.fastp.json
│       ├── Sample_D_R1.fastq.gz
│       ├── Sample_D_R1.trimmed.fastq.gz
│       ├── Sample_D_R2.fastq.gz
│       ├── Sample_D_R2.trimmed.fastq.gz
│       ├── snips.sh
│       ├── thingy.sh
│       └── trimreads
│           ├── multiqc_data
│           │   ├── fastp_filtered_reads_plot.txt
│           │   ├── fastp-insert-size-plot.txt
│           │   ├── fastp-seq-content-gc-plot_Read_1_After_filtering.txt
│           │   ├── fastp-seq-content-gc-plot_Read_1_Before_filtering.txt
│           │   ├── fastp-seq-content-gc-plot_Read_2_After_filtering.txt
│           │   ├── fastp-seq-content-gc-plot_Read_2_Before_filtering.txt
│           │   ├── fastp-seq-content-n-plot_Read_1_After_filtering.txt
│           │   ├── fastp-seq-content-n-plot_Read_1_Before_filtering.txt
│           │   ├── fastp-seq-content-n-plot_Read_2_After_filtering.txt
│           │   ├── fastp-seq-content-n-plot_Read_2_Before_filtering.txt
│           │   ├── fastp-seq-quality-plot_Read_1_After_filtering.txt
│           │   ├── fastp-seq-quality-plot_Read_1_Before_filtering.txt
│           │   ├── fastp-seq-quality-plot_Read_2_After_filtering.txt
│           │   ├── fastp-seq-quality-plot_Read_2_Before_filtering.txt
│           │   ├── llms-full.txt
│           │   ├── multiqc_citations.txt
│           │   ├── multiqc_data.json
│           │   ├── multiqc_fastp.txt
│           │   ├── multiqc_general_stats.txt
│           │   ├── multiqc.log
│           │   ├── multiqc.parquet
│           │   ├── multiqc_software_versions.txt
│           │   └── multiqc_sources.txt
│           └── multiqc_report.html
└── truth_snps.vcf
#in retrospect I think my organization is insane I guess
```

### Results

| Sample | Filter | TP | FP | FN | Precision | Recall | F1 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A | raw | 4,875| 0| 125 | 1.0000 | 0.9750|  0.9873|
| A | gentle | 4,875|  0| 125 |  1.0000 | 0.9750|  0.9873|
| A | strict | 4,772| 0 | 228| 1.000 | 0.9544| 0.9767 |
| B | raw | 4,422 |  23 | 578 | 0.9948| 0.8844 |  0.9364 |
| B | gentle |  4,422| 23 |  578 |  0.9948 |  0.8844|  0.9364|
| B | strict | 4,347 | 0 | 653 | 1.0000 | 0.8694|  0.9301|
| C | raw |  4,871| 2 | 129 | 0.9996 | 0.9742 | 0.9867 |
| C | gentle | 4,871| 2| 129 | 0.9996 | 0.9742 | 0.9867 |
| C | strict | 4,772 |  0| 228| 1.0000 |  0.9544 |  0.9767 |
| D | raw | 4,859 | 15| 141| 0.9969| 0.9718 |  0.9842 |
| D | gentle | 4,859 |  15 | 141| 0.9969 | 0.9718 | 0.9842 |
| D | strict |  4,761|  0| 239|  1.0000 | 0.9522|  0.9755 |

## Assignment Analysis - Questions to answer
fyi I like em dashes and used them irl before ai so if you see any thats me, not a computer!

Minimum one paragraph each.

> How did samples differ from each other in read count versus in read quality? Why does each matter for SNP calling?
I think samples A & C seemed to be the best overall, sample B seems to have been the lower quality read etc.
Well, I know high read count doesnt necessarily mean good quality- so something with a high count/depth may also contain a lot of junk, and a good read quality alone doesnt necessarily mean you got a good SNP call. I think both high coverage and good quality/accuracy of reads are kind of required in tandem to produce a quality SNP call. 

> What are the relative merits and drawbacks of filtering? Interpret the above chart in terms of the original quality issues, and how those yielded different outcomes. When is filtering a good idea vs when it is it a bad idea? Think specifically about false positives vs false negatives.
I think stricter filtering, while it works really well to get rid of the false positives, also gets rid of false negatives (true positives?), which I think seems to in turn bring down the final F1 score- as seen in Sample A. I think that maybe more stringent filtering is better for when youre starting with low quality/low coverage, but gentle is better for higher quality reads so you dont loose too many true positives via false negatives. 

> Pick **two false negatives** and **two false positives**, from any sample. For each, tell me the sample, tell me the chromosome and coordinate location, put in a screenshot of IGV or JBrowse, and explain the specific cause of the FN or FP call.

<img width="1423" height="703" alt="image" src="https://github.com/user-attachments/assets/724c38e3-ecc8-40c5-95ed-6b13723f06f5" />
False Positive, Sample D raw. NC_001148.4:851997. There is really only one read supporting the alt G, and the phred score is also pretty low. Sample D was the low quality sample, plus with the super low read depth of 1, so maybe this call was a FP because of a problem with the sample itself? The mapping quality was pretty good which is why I'm not sure it's really a coverage thing? It seems like it was just a mistake or artifact.

<img width="1423" height="662" alt="image" src="https://github.com/user-attachments/assets/dbdfe512-ac2d-4945-b7bb-95a7cacce1c0" />
Sample B raw FP. NC_001136.10:139214. Low coverage sample. Phred score is extremely low at 3.44, but it has very high local read depth (52!) so coverage in this specific region wasnt too bad. Maybe a sequencing/amplification error as the DP4 looks like is supports the reference allele? (_30|19_|2|1)

<img width="1423" height="662" alt="image" src="https://github.com/user-attachments/assets/b5f7be78-4791-4326-814f-65f118aaaf4b" />
Sample D strict False Negative. NC_001135.5:235654. Again with the low qual sample. The A->G call was correct, but in the track for Sample D.sorted.bam there is a T- so I think this FN is just a misread or alignment error.

<img width="1463" height="705" alt="image" src="https://github.com/user-attachments/assets/7d885e16-0a84-4725-b05e-847490082144" />
Sample C raw FN. NC_001137.3:447151. Both my soft and strict filtering indicate this as a FN I think. But also, 17 out of 18 reads supports this as an A allele. Could this actually be an error or misread in the truth set? Otherwise maybe its a FN because of the read support- the program thinks its a true negative because it is an unexpected variant. I think that may be the answer! 

## AI Analysis - Pipeline Audit

This is an evaluation of the pipeline you generated at the beginning of the learning module. Provide full sentences and thoughtful rationale.

Model used: Chatgpt

Date generated: I did not keep track of this but I did it like a week before it was due for the initial submission.

Exact prompt: “Could you please write me a complete short-read SNP calling pipeline for a haploid fungal genome, starting from paired FASTQ and ending at a filtered VCF.”

Minimum one paragraph each.

> Three things it got right.
I think it got the samtools sorting mostly correct? and some of the bcftools filtering & syntax, but I think in general the syntax strays pretty far from what I've learned in class. I'm not sure about how flexible syntax can be to get the same result for a specific task, so I'm really not sure if some of this code is junk or not.

> Three things you don't understand and would want to learn more about before using. Or do you understand all of it? If so be ready to answer questions about it.
For one, syntax flexibility. I think in general theres like 100 ways to do something that'll yield the same results, but I'm not really sure how much variability like that there is in code/for specific tools like bcftools. I think I also need to learn a bit more about interpreting the results from these pipelines in general- I dont have much of a background in genetics etc so some of this has been a little over my head. I also need to learn a bit more about flags- I understand them better now after this class, but flags for specific tools are still easy for me to get mixed around.

> How specifically would you assess the results of this pipeline for accuracy?
I would likely cross-reference it with either the coursework pages directly, potentially with other published pipelines, and maybe even with ai again. Sometimes to test these I just run the code and see what errors pop up (I have NEVER received error-free code from ai, sometimes its been 100% junk!)

> What did the labs teach you that turned out to matter for evaluating the AI-generated code?
I mean all of the labs together gave me a much better idea of how the code works- flag functionality and syntax. Especially the later- I think in the ai code I'm seeing a lot of nonsensical syntax. I already have an inherent distrust of what ai tells me anyways. I also learned how to write the code for individual steps like sorting and using bcftools which has made spotting some of these errors in ai easier. 

> What is the value of learning about a computational genomics task before using AI for it — or is there none?
    I think this is pretty clear- sure I could ask AI to do this all for me and it likely could eventually, however I believe it is necessary to have a fundamental understanding of what the code is and how specifically it functions. AI likes to write a lot of extra superfluous code for some reason, which I think would increase the chance for errors and cause extra work to fix. 
