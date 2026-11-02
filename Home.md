Welcome to the EPP622_2026_SNPcalling wiki!
# Lab Notebook Wiki — Template

**Each command needs a comment.** What are you running and why? No need to be too long, but something like "Running FastQC to check the quality of the reads."

Your Name: Lark Trott

Server: Sphinx (or Isaac?)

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

MultiQC report path and name: `_______`


| Sample | Reads before | Reads after | Mean length before | Mean length after |
| --- | --- | --- | --- | --- |
| A | 1.6m | 1.6m | \- | \- |
| B | 0.4m | 0.3m | \- | \- |
| C | 1.6m | 1.6m | \- | \- |
| D | 1.6m | 1.6m | \- | \- |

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

MultiQC report path and name: `/lustre/isaac24/proj/UTK0505/ltrott/test_2/3_step/multiqc_data`

| Sample | % mapped | % properly paired | Mean depth |
| --- | --- | --- | --- |
| A | \- | \- | \- |
| B | \- | \- | \- |
| C | \- | \- | \- |
| D | \- | \- | \- |

## Step 4: Variant Calling (bcftools mpileup + call)

### Commands

Usual steps- make new directory for myself, copy over needed files from previous steps directory (symbolic links havent been working for me on my laptop) and then nano'd a couple .sh. Little confused but still seems to work. Not sure what to same file hence "sac.thing*" lol. Bcftools stats command to check out variants I think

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
#filtering gentle: bcftools filter -s LowQual -e 'QUAL<20 || INFO/DP<5' sac.thing.raw.bcf -O z -o soft_filt.bcf.gz
#filtering stringent: bcftools filter -e 'QUAL<30 || DP<10 || MQ<40' soft_filt.bcf.gz -O z -o hard_filt.bcf.gz

#Viewing?: bcftools stats hard_filt.bcf.gz | less -S
bcftools stats soft_filt.bcf.gz | less -S

```
I also gunzip -k these (-k flag to keep originals) bcause I wasnt sure abt whether or not I should? But doesnt seem like it matters wit the -O? 

```bash
# bcftools stats on gentle
# bcftools stats on stringent

# Okay I'm trying to compare all of these together with the help of the internet: bcftools stats -S soft_filt.bcf hard_filt.bcf.gz > compare.stats
#didnt make the index I wanted, but it made a directory called /comparison_plots that has some stuff in it?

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

## Step 6: Evaluation Against the Truth Set

### Commands

Link to the provided evaluate_snps_v4.py and truth_snps.vcf. Find the precision, recall and F1 for gently filtered and stringently filtered SNP sets.

Example of how to run evaluate_snps_v4.py:

```bash
python3 evaluate_snps_v4.py \
    --truth truth_snps.vcf --calls <yourvcffile> \
    --all-samples --tag strict --outdir outdir
```

```
code
```

## Directory structure

From `this folder` that holds all my analysis, here is the directory structure (paste the output of: `tree .`):

```
#output of tree command:
```

### Results

| Sample | Filter | TP | FP | FN | Precision | Recall | F1 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A | raw | \- | \- | \- | \- | \- | \- |
| A | gentle | \- | \- | \- | \- | \- | \- |
| A | strict | \- | \- | \- | \- | \- | \- |
| B | raw | \- | \- | \- | \- | \- | \- |
| B | gentle | \- | \- | \- | \- | \- | \- |
| B | strict | \- | \- | \- | \- | \- | \- |
| C | raw | \- | \- | \- | \- | \- | \- |
| C | gentle | \- | \- | \- | \- | \- | \- |
| C | strict | \- | \- | \- | \- | \- | \- |
| D | raw | \- | \- | \- | \- | \- | \- |
| D | gentle | \- | \- | \- | \- | \- | \- |
| D | strict | \- | \- | \- | \- | \- | \- |

## Assignment Analysis - Questions to answer

Minimum one paragraph each.

> How did samples differ from each other in read count versus in read quality? Why does each matter for SNP calling?

> What are the relative merits and drawbacks of filtering? Interpret the above chart in terms of the original quality issues, and how those yielded different outcomes. When is filtering a good idea vs when it is it a bad idea? Think specifically about false positives vs false negatives.

> Pick **two false negatives** and **two false positives**, from any sample. For each, tell me the sample, tell me the chromosome and coordinate location, put in a screenshot of IGV or JBrowse, and explain the specific cause of the FN or FP call.

## AI Analysis - Pipeline Audit

This is an evaluation of the pipeline you generated at the beginning of the learning module. Provide full sentences and thoughtful rationale.

Model used: Chatgpt

Date generated:

Exact prompt:

Minimum one paragraph each.

> Three things it got right.

> Three things you don't understand and would want to learn more about before using. Or do you understand all of it? If so be ready to answer questions about it.

> How specifically would you assess the results of this pipeline for accuracy?

> What did the labs teach you that turned out to matter for evaluating the AI-generated code?

> What is the value of learning about a computational genomics task before using AI for it — or is there none?
    I think this is pretty clear- sure I could ask AI to do this all for me and it likely could, however I believe it is necessary to have a fundamental understanding of what the code is and how specifically it functions. AI likes to write a lot of extra superfluous code for some reason, which I think would increase the chance for errors and cause extra work to fix. 
