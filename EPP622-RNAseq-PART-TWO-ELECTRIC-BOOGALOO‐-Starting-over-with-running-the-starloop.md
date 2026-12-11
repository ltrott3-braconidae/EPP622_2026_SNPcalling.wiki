Ive made a second page here because the previous page was a mess. I was having some errors previously where I hadnt created all of the necessary bam files from all of the samples in the Ryan files set, which was then screwing up the R portion of this project!

Last night I ran my script called starloop.sbatch, but I got kicked off isaac at some point while it was running, and after checking with my samtest2 script (seen on the first page) I confirmed my worries that the files were corrupted/empty. 
Heres the starloop.sbatch:
```
#!/bin/bash
#SBATCH -J starloop
#SBATCH --account isaac-UTK0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time 0-05:00:00
#SBATCH --nodes=1
#SBATCH --mem=10G
#SBATCH --cpus-per-task=20

module load star/2.7.6a

for R1 in *_1.fastq.gz; do
  R2=$( sed 's/_1/_2/' <(echo $R1) )
  BASE=$( basename $R1 | sed 's/_1.fastq.gz//g')

  STAR \
    --genomeDir /lustre/isaac24/proj/UTK0505/ltrott/final/index_star/index_star \
    --readFilesIn $R1 $R2 \
    --runThreadN 16 \
    --readFilesCommand zcat \
    --outFileNamePrefix ${BASE}. \
    --outSAMtype BAM SortedByCoordinate \
    --outTmpDir ./tmp_${BASE}/
done
#edited the genomeDir filepath to make sure it works correctly lol
```
and this should make all of the bam files I need. LOL what I failed to see what that my genomeDir was set to the wrong directory, which resulted in empty bam files. I didnt realizing this until I ran 
```
cat slurm-*.out
```
which was recommended to me via ai, and the output from that command told me exactly why everything failed. Heres an example:
```
Dec 10 17:26:43 ...... FATAL ERROR, exiting
Dec 10 17:26:43 ..... started STAR run
Dec 10 17:26:44 ..... loading genome

EXITING because of FATAL ERROR: could not open genome file ./Star_index//genomeParameters.txt
SOLUTION: check that the path to genome files, specified in --genomeDir is correct and the files are present, and have user read permsissions
```
So I removed all of the empty bams with a good old fashioned rm *bam command, and then fixed the starloop script. WHICH ONCE AGAIN FAILED TO RUN, but this time it was because:
```
Dec 10 17:26:47 ...... FATAL ERROR, exiting

EXITING because of fatal ERROR: could not make temporary directory: ./tmp_Col_0h_rep1//
SOLUTION: (i) please check the path and writing permissions 
 (ii) if you specified --outTmpDir, and this directory exists - please remove it before running STAR
```
LOLOLOL ARGH
I rm -r Col*, which was a stupid thing to do because now I lost all of my fastq.gz files WHY AM I LIKE THIS I AM SO TIRED
I ALSO JUST REALIZED THE DIRECTORIES I NEEDED TO REMOVE STARTED WITH tmp_Col AAAAAAAAAA

Before I forget, heres that longass env I have to activate before running featureCounts:
```
conda activate /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/conda/featurecounts
```
I actually have all of the fastq files, but theyre just in a different directory (star). SO HERE WE GO AGAIN I GUESS.
I moved the starloop to the star directory that has all of the symbolic links to the fastq files I need. SO FINGERS CROSSED IT WORKS THIS TIME AND I DONT HAVE TO KEEP DOING A BILLION FIXES is this really what coding is like for everyone????

I think its working this time? It didnt stop running after a minute like it has in the past. Computer PLS compute!
10 minutes later and it's still running I think we did it folks.
Fun thing I learned to do:
```
ls -lh *bam
``` 
which shows my that the bam files are being created properly:
```
-rw-r--r-- 1 ltrott3 isaac2846 2.9G Dec 11 12:52 Col_0h_rep1.Aligned.sortedByCoord.out.bam
-rw-r--r-- 1 ltrott3 isaac2846 2.8G Dec 11 12:57 Col_0h_rep2.Aligned.sortedByCoord.out.bam
-rw-r--r-- 1 ltrott3 isaac2846 2.7G Dec 11 13:01 Col_0h_rep3.Aligned.sortedByCoord.out.bam
-rw-r--r-- 1 ltrott3 isaac2846    0 Dec 11 13:01 Col_3h_rep1.Aligned.sortedByCoord.out.bam
```
bcause theyre going from 0 to 2+G! The last one is still running btw. 
EVERYTHING WORKED 
Okay- So now I am rerunning samtest2:
```
for bamfile in *.bam; do
    if ! samtools quickcheck "$bamfile"; then
        echo "Skipping corrupted or empty BAM: $bamfile"
        continue
    fi

    SAMPLE=${bamfile%.out.bam}
    echo "Processing $SAMPLE"

    samtools stats -@ 2 "$bamfile" > "$SAMPLE.stats.txt"
    samtools flagstat -@ 2 "$bamfile" > "$SAMPLE.flagstat.txt"
    samtools coverage "$bamfile" > "$SAMPLE.coverage.txt"
done

multiqc .
```
I removed the # I had infront of the multiqc . after first checking to make sure itd work by running it for a second and then cancelling. Taking a while to run.

Hell yeah it worked. Heres the file path to the multiqc report:
```
/lustre/isaac24/proj/UTK0505/ltrott/final/star/multiqc_actualreport.html
```
I renamed it
Anyways
File path for all the bams:
```
/lustre/isaac24/proj/UTK0505/ltrott/final/star/Col_*.bam
```
On to the featureCounts again:
```
module load anaconda3/2024.06
conda activate /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/conda/featurecounts

featureCounts \
    -p \
    -s 2 \
    -T 8 \
    -t gene \
    -g ID \
    -F GTF \
    -a genomic_modified.gff \
    -o combined.counts.txt \
    *bam
```
I copypasted this from the ryan files, but its effectively the same order of stuff I did to make sure it works. Which it did. Unrelated, I think the subread featureCounts header thingy that pops up when its running is really neat. 
R is getting a little confusing and I am having to use some ai to help me get this right. I realized that the working directory I had used for myself was not the correct one, so it was using the wrong version of the combined stats for the table. 
R stuff:
```
setwd("/lustre/isaac24/proj/UTK0505/ltrott/final/star")
> fc <- read.table("combined.counts.txt", header = TRUE, row.names = 1, comment.char = "#", sep = "\t")
> ncol(fc) 
> count_matrix <- fc[, 6:ncol(fc)]
> colnames(count_matrix) <- gsub("\\.Aligned\\.sortedByCoord\\.out\\.bam$", "", colnames(count_matrix))
> head(count_matrix)
               Col_0h_rep1 Col_0h_rep2 Col_0h_rep3 Col_3h_rep1 Col_3h_rep2 Col_3h_rep3
gene-AT1G01010         674         622         614         574         636         572
gene-AT1G01020         692         694         592         621         674         614
gene-AT1G03987           0           0           0           0           0           0
gene-AT1G01030         251         224         206         314         344         299
gene-AT1G01040        2026        2213        1898        2214        2380        2032
gene-AT1G03993           0           0           2           4           3           2
```
hmm 
```
samples <- read_csv("/lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/star_data.csv")
samples <- samples[samples$sample_id %in% colnames(count_matrix), ]
samples$treatment <- factor(samples$treatment)
> samples$time      <- factor(samples$time)
> samples$replicate <- factor(samples$replicate)
count_matrix <- count_matrix[, samples$sample_id]
dds <- DESeqDataSetFromMatrix(countData = count_matrix, colData = samples, design = ~ time)
```
Run DESeq and make plots
```
dds <- DESeq(dds)
plotDispEsts(dds)
```
<img width="552" height="328" alt="image" src="https://github.com/user-attachments/assets/a0a93f27-f2bf-4370-83cf-6fc741021952" />

```
> res <- results(dds)
> head(res)
log2 fold change (MLE): time 3h vs 0h 
Wald test p-value: time 3h vs 0h 
DataFrame with 6 rows and 6 columns
                 baseMean log2FoldChange     lfcSE      stat     pvalue      padj
                <numeric>      <numeric> <numeric> <numeric>  <numeric> <numeric>
gene-AT1G01010  613.82382     -0.1445844 0.1049900 -1.377126 0.16847336 0.3055532
gene-AT1G01020  645.63910     -0.0935370 0.1034252 -0.904392 0.36578732 0.5341130
gene-AT1G03987    0.00000             NA        NA        NA         NA        NA
gene-AT1G01030  271.26827      0.4465931 0.1511514  2.954607 0.00313067 0.0112958
gene-AT1G01040 2117.04157      0.0666153 0.0678095  0.982389 0.32590821 0.4934589
gene-AT1G03993    1.81662      2.0911582 1.9493101  1.072768 0.28337505        NA

> summary(res)
out of 26084 with nonzero total read count
adjusted p-value < 0.1
LFC > 0 (up)       : 4865, 19%
LFC < 0 (down)     : 4501, 17%
outliers [1]       : 12, 0.046%
low counts [2]     : 2991, 11%
(mean count < 2)
[1] see 'cooksCutoff' argument of ?results
[2] see 'independentFiltering' argument of ?results
```

then some other things:

```
res_ord <- res[order(res$padj, -abs(res$log2FoldChange)),]
write.csv(res_ord, file="star_featurecounts_results.csv")
resultsNames(dds)
vsd <- vst(dds)
plotPCA(vsd, intgroup = c("time"))
```
<img width="573" height="217" alt="image" src="https://github.com/user-attachments/assets/14170b71-0f94-4bdb-a7c4-1b27454e9d22" />

```
res_time <- results(dds, alpha = 0.05, contrast = c("time", "3h", "0h"))
plotMA(res_time, ylim=c(-12,12))
```
<img width="364" height="289" alt="image" src="https://github.com/user-attachments/assets/bfe153d3-e1e3-4110-a7f3-8a594fc3faaa" />

Maybe thats a lot of extra crap. I want to get this heatmap DONE comeon

```
idx <- identify(res$baseMean, res$log2FoldChange)
rownames(res)[idx]
res_sig <- as.data.frame(res[ which(res$padj < 0.05),])
res_sig <- res_sig[order(res_sig$padj, -abs(res_sig$log2FoldChange)),]
write.csv(res_sig, file="star_featurecounts_sig_results.csv")
```
VOLCANO

```
EnhancedVolcano(res, x = 'log2FoldChange',
                lab = row.names(res),
                pCutoff = 1e-100,
                FCcutoff = 2,
                y = 'padj',)
```
<img width="1187" height="847" alt="image" src="https://github.com/user-attachments/assets/0291dfb8-a473-47a4-8f1e-8b530e6e0105" />
Volcano!!
FINALLY THE HEATMAP

```
mat <- assay(vsd)[ head(order(-abs(res$log2FoldChange)), 20), ]
mat <- mat - rowMeans(mat) 
mat <- data.frame(mat)

pheatmap(mat, cluster_rows=TRUE, show_rownames=TRUE,
         cluster_cols=TRUE)
```

<img width="629" height="458" alt="image" src="https://github.com/user-attachments/assets/aee75c3a-9fe2-4207-9473-6b22e49fad84" />
<img width="378" height="177" alt="image" src="https://github.com/user-attachments/assets/743d1852-c1d6-4a9e-966a-2b64b9810c79" />

SUCCESS. I am so ready to be done.
REFLECTION:
I ran this code with the help of ai, so heres that with the outputs:
```
for log in *.Log.final.out; do
>     echo "=== $log ==="
>     grep -E "Uniquely mapped reads %|% of reads mapped to multiple loci|% of reads mapped to too many loci|% of reads unmapped" "$log"
> done
=== Col_0h_rep1.Log.final.out ===
                        Uniquely mapped reads % |	97.06%
             % of reads mapped to multiple loci |	1.36%
             % of reads mapped to too many loci |	0.01%
       % of reads unmapped: too many mismatches |	0.00%
                 % of reads unmapped: too short |	1.58%
                     % of reads unmapped: other |	0.00%
=== Col_0h_rep2.Log.final.out ===
                        Uniquely mapped reads % |	97.01%
             % of reads mapped to multiple loci |	1.34%
             % of reads mapped to too many loci |	0.01%
       % of reads unmapped: too many mismatches |	0.00%
                 % of reads unmapped: too short |	1.64%
                     % of reads unmapped: other |	0.00%
=== Col_0h_rep3.Log.final.out ===
                        Uniquely mapped reads % |	96.98%
             % of reads mapped to multiple loci |	1.36%
             % of reads mapped to too many loci |	0.01%
       % of reads unmapped: too many mismatches |	0.00%
                 % of reads unmapped: too short |	1.65%
                     % of reads unmapped: other |	0.00%
=== Col_3h_rep1.Log.final.out ===
                        Uniquely mapped reads % |	97.06%
             % of reads mapped to multiple loci |	1.32%
             % of reads mapped to too many loci |	0.01%
       % of reads unmapped: too many mismatches |	0.00%
                 % of reads unmapped: too short |	1.61%
                     % of reads unmapped: other |	0.00%
=== Col_3h_rep2.Log.final.out ===
                        Uniquely mapped reads % |	97.22%
             % of reads mapped to multiple loci |	1.25%
             % of reads mapped to too many loci |	0.01%
       % of reads unmapped: too many mismatches |	0.00%
                 % of reads unmapped: too short |	1.53%
                     % of reads unmapped: other |	0.00%
=== Col_3h_rep3.Log.final.out ===
                        Uniquely mapped reads % |	97.00%
             % of reads mapped to multiple loci |	1.39%
             % of reads mapped to too many loci |	0.01%
       % of reads unmapped: too many mismatches |	0.00%
                 % of reads unmapped: too short |	1.60%
                     % of reads unmapped: other |	0.00%
```
I dont think I'm seeing any red flags. I'm not really entirely sure with this stuff, but I think the low percentages in all the categories following the uniquely mapped reads % implies to me at least that things were fairly clean. Also I read somewhere that standard % for uniquely mapped reads can be around 85-90%, so I think the 97+% probably means its extra clean.
Then, I had ai help me with code for looking at the featureCounts stuff so here that is (I was trying to make sure I was looking at the correct information etc and trying not to just sift thru files till I found the info I needed hence the ai code stuff fyi):

```
> fc_sum <- read.table("combined.counts.txt.summary", header = TRUE, row.names = 1)
> fc_pct <- round(sweep(fc_sum, 2, colSums(fc_sum), "/") * 100, 2)
> fc_pct[rowSums(fc_sum) > 0, ]
                        Col_0h_rep1.Aligned.sortedByCoord.out.bam
Assigned                                                    95.68
Unassigned_MultiMapping                                      3.46
Unassigned_NoFeatures                                        0.57
Unassigned_Ambiguity                                         0.29
                        Col_0h_rep2.Aligned.sortedByCoord.out.bam
Assigned                                                    95.73
Unassigned_MultiMapping                                      3.43
Unassigned_NoFeatures                                        0.55
Unassigned_Ambiguity                                         0.29
                        Col_0h_rep3.Aligned.sortedByCoord.out.bam
Assigned                                                    95.71
Unassigned_MultiMapping                                      3.49
Unassigned_NoFeatures                                        0.53
Unassigned_Ambiguity                                         0.28
                        Col_3h_rep1.Aligned.sortedByCoord.out.bam
Assigned                                                    95.70
Unassigned_MultiMapping                                      3.31
Unassigned_NoFeatures                                        0.71
Unassigned_Ambiguity                                         0.28
                        Col_3h_rep2.Aligned.sortedByCoord.out.bam
Assigned                                                    95.85
Unassigned_MultiMapping                                      3.16
Unassigned_NoFeatures                                        0.71
Unassigned_Ambiguity                                         0.27
                        Col_3h_rep3.Aligned.sortedByCoord.out.bam
Assigned                                                    95.54
Unassigned_MultiMapping                                      3.47
Unassigned_NoFeatures                                        0.72
Unassigned_Ambiguity                                         0.28
```
Assigned I think is referring to reads that have aligned uniquely to a single annotated gene(?), unassigned due to multimapping I think then is like the reads align to multiple genes and are therefore not included in the count because it would inaccurately inflate the # of reads?  No features must mean the read mapped somewhere unimportant/unannotated? Ambiguity I think may be a bit similar to multimapping, but cant tell the difference between genes mapped to a single region idk if that makes sense I am just really tired. I think if the numbers were really high in unassigned no features I would be concerned if the library was correct. 

Looking at the PCA it def looks like the samples grouped by time treatment, which iirc theyre technical replicates so that would make sense. If they were misbehaving I would start with assessing my methodology first and probably review my code to see if I messed something up, which if these pages indicate anything it is that I consistently mess my code up LOL. Dropping replicates is never the ideal solution- I am always concerned with statistical power and building a stable dataset. 

Okay so I think that if I am missing genes or annotated isoforms in the .gff file I used for featureCounts, it would sort genes as unmapped/no features and likely miss mapping to really important genes.
