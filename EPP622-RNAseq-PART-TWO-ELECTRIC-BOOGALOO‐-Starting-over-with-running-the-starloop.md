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
I removed the # I had infront of the multiqc . after first checking to make sure itd work by running it for a second and then cancelling. I'm not sure but I think it may take a bit to run. I think after this tho I should be able to finish this project up?
