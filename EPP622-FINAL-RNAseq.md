Okay so I am doing the RNAseq final here, which looks to me like I am following along with the Ryan labs linked here: https://github.com/ryandkuster/EPP_575_RNA_26/wiki

```
#Setup:
mkdir final
# this is in lustre/isaac24/proj/UTK0505/ltrott
#I had reviewed the stuff in the module4_rnaseq_data, looked into the R directory, and found the install_prereqs.R file, so I chose to copy that over into my final directory bcause I thought thatd be helpful down the line. However I am silly and I had initially accidentally renamed it a few different times so:

cp install_prereqs.R /lustre/isaac24/proj/UTK0505/ltrott/test3
mv test3 install_prereqs.R
#to rename:
mv install_prereqs.R ./test_3
#then I realized I put it in the wrong directory, which then also required a rename LOL:
mv install_prereqs.R ../ltrott
mv ltrott ./final/intall_prereqs.R
#off to a great start!!
```

reviewing the materials from the Ryan files, I am now following along with the lab, starting with lab 02 (as 01 looked to be largely introductory)

```
#for symbolic links to the dataset:
ln -s /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/*fastq.gz .
#module loading for the first part of this lab:
module load fastqc/0.11.9
#and finally running the fastqc on the linked data:
mkdir fastqc_output
fastqc -o fastqc_output -t 10 Col_0h_rep1_1.fastq.gz Col_0h_rep1_2.fastq.gz
```
Also looks like I'll need to securecopy some stuff to my desktop, so here's the code for that:
```
scp -r ltrott@login.isaac.utk.edu:/lustre/isaac24/proj/UTK0505/ltrott/final/fastqc_output/*html
```
lol I always forget to do my scp on a different terminal than the one I'm logged into isaac for. ANYWAYS.

So not using the conda environment in the Ryan files, I activated my (snps) environment to run a multiqc on the reports in my fastqc_output directory:
```
conda activate snps
multiqc .
```
I like that I can just use "." . I also used the mv command to rename the multiqc_report.html as I already had one named that.

```
~ % scp -r ltrott3@login.isaac.utk.edu:/lustre/isaac24/proj/UTK0505/ltrott/final/fastqc_output/multiqc_report_final.html ~/Downloads
```
Made a couple directories for the next steps- star and index_star, then proceeded to do symbolic links:
```
#in the star directory:
 ln -s /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/raw/*fastq.gz .
#in the index_star directory:
ln -s /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/data/reference/* .
#back to star, running this as per the lab instructions:
bash /lustre/isaac24/proj/UTK0505/module4_rnaseq_data/src/scripts/srun.sh # optional, if resources haven't been requested
module load star/2.7.6a
```
After some tooling around, I was able to get this script working correctly to run STAR:
```
STAR --runMode genomeGenerate --genomeDir ./index_star --genomeFastaFiles ./GCA_000001735.2_TAIR10.1_genomic.fna --runThreadN 8 --genomeSAindexNbases 12 --sjdbGTFfile ./genomic_modified.gff --sjdbGTFtagExonParentTranscript Parent--sjdbOverhang 149
```
Yay that worked! I was having problems as I had added the ./index_star before some of the files as per the script provided by the Ryan files, however I was already in that directory so it was causing fatal errors! I am pleased with myself for figuring it out! I had also initially made a nano with this script too as I thought it'd make it easier to edit, and then when I got the same errors again I retyped the code itself from the Ryan files etc etc. 

Hmm when tring to run this:
```
STAR \
 --genomeDir ./index_star/index_star \    #this is where I added the extra directory path
 --readFilesIn ./Col_0h_rep1_1.fastq.gz ./Col_0h_rep1_2.fastq.gz \
 --runThreadN 8 \
 --readFilesCommand zcat \
 --outFileNamePrefix ./Col_0h_rep1. \
 --outSAMtype BAM SortedByCoordinate
```
 I am getting this error:
```
Dec 10 11:34:18 ..... started STAR run
Dec 10 11:34:18 ..... loading genome

EXITING because of FATAL ERROR: could not open genome file ./index_star//genomeParameters.txt
SOLUTION: check that the path to genome files, specified in --genomeDir is correct and the files are present, and have user read permsissions

Dec 10 11:34:18 ...... FATAL ERROR, exiting
```
And I cant seem to find the genome parameters.txt file that it needs. So I think I'm missing a step somewhere in my setup? IDK. 
Used Tree command to search for this file- I had two separate index_star directories somehow?? So I made a change to the script to reflect that, which I've now added to what I've recorded here. Ran very nicely once I got that figured out!

So, for the samtools stats things, I am going to go back a few pages and borrow some script from test 2.
Which hasnt been working because of my bogus file paths and also I made the mistake of moving a file to a different directory, which seemed like a good idea at the time, but in doing so the file got corrupted. I'll never move another file again LOL (jk). 

So I've still been having issues- Im rerunning the STAR stuff to overwrite the corrupted file with a working one, and then I used a little bit of ai to make this new script:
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
Which maybe in retrospect I should delete that multiqc part- I had tested this and now I have a buncha junk multiqc reports floating around. Whoops. But it seems like its all working now? 

report filepath: /lustre/isaac24/proj/UTK0505/ltrott/final/multiqc_report_3.html
idk if I need to include this, but just in case?:
```
SN      raw total sequences:    51099723        # excluding supplementary and secondary reads
SN      filtered sequences:     0
SN      sequences:      51099723
SN      is sorted:      1       # sorted by coordinate
SN      1st fragments:  25551474
SN      last fragments: 25548249
SN      reads mapped:   51099723
SN      reads mapped and paired:        51094264        # paired-end technology bit set + both mates mapped
SN      reads unmapped: 0
SN      reads properly paired:  51094264        # proper-pair bit set
SN      reads paired:   51099723        # paired-end technology bit set
SN      reads duplicated:       0       # PCR or optical duplicate bit set
SN      reads MQ0:      32230   # mapped and MQ=0
SN      reads QC failed:        0
SN      non-primary alignments: 1104459
SN      supplementary alignments:       0
SN      total length:   7361981965      # ignores clipping
SN      total first fragment length:    3689858283      # ignores clipping
SN      total last fragment length:     3672123682      # ignores clipping
SN      bases mapped:   7361981965      # ignores clipping
SN      bases mapped (cigar):   7324443120      # more accurate
SN      bases trimmed:  0
SN      bases duplicated:       0
SN      mismatches:     0       # from NM fields
SN      error rate:     0.000000e+00    # mismatches / bases mapped (cigar)
SN      average length: 144
SN      average first fragment length:  144
SN      average last fragment length:   144
SN      maximum length: 150
SN      maximum first fragment length:  150
SN      maximum last fragment length:   150
SN      average quality:        39.4
SN      insert size average:    293.5
SN      insert size standard deviation: 165.5
SN      inward oriented pairs:  25539486
SN      outward oriented pairs: 7646
SN      pairs with other orientation:   0
SN      pairs on different chromosomes: 0
SN      percentage of properly paired reads (%):        100.0
```
I am now prepping some files for the DESeq2 portion of this project. I made a new directory again called /counts, and then I have this code I've been trying out but am currently getting an error AGAIN:
```
featureCounts     -p     -s 2     -T 8     -t gene     -g ID     -F GTF     -a genomic_modified.gff     -o Col_0h_rep1.counts.txt     Col_0h_rep1.Aligned.sortedByCoord.out.bam

ERROR: invalid parameter: 'Col_0h_rep1.Aligned.sortedByCoord.out.bam' 
```
I had tried to symbolically link the sorted bam file there into the new directory, and while it allegedly works, IDK whats happening actually.
After way more tooling around than it shouldve taken, finally I was able to make this work by typing the entire filepath(lustre/isaac24/proj/UTK0505/ltrott/final/(file)) to the original bam file instead of trying to use the symbolic link that I had created. IDK why I have so many issues with symbolic links.
I've been using the following code to check symbolic links:
```
ls -lhL Col_0h_rep1.Aligned.sortedByCoord.out.bam
```

Heres the summary thing?:
```
Status  /lustre/isaac24/proj/UTK0505/ltrott/final/Col_0h_rep1.Aligned.sortedByCoord.out.bam
Assigned        49949652
Unassigned_Unmapped     0
Unassigned_Read_Type    0
Unassigned_Singleton    0
Unassigned_MappingQuality       0
Unassigned_Chimera      0
Unassigned_FragmentLength       0
Unassigned_Duplicate    0
Unassigned_MultiMapping 1808297
Unassigned_Secondary    0
Unassigned_NonSplit     0
Unassigned_NoFeatures   296207
Unassigned_Overlapping_Length   0
Unassigned_Ambiguity    150026
```
IDK I probably dont need that but I wanted evidence that this coding nonsense is working.
Now, I am going to attempt R but I'm going to use the ondemand instead of my standard terminal:



NEXT:
A DESeq2 (or equivalent) results table of differentially expressed genes, with your significance thresholds stated explicitly.
At least two diagnostic/result plots — e.g. PCA or sample-distance heatmap, plus an MA plot or volcano plot.

