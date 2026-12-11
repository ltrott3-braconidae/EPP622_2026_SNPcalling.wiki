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
    --genomeDir ./Star_index \
    --readFilesIn $R1 $R2 \
    --runThreadN 16 \
    --readFilesCommand zcat \
    --outFileNamePrefix ${BASE}. \
    --outSAMtype BAM SortedByCoordinate \
    --outTmpDir ./tmp_${BASE}/
done

```
and this should make all of the bam files I need.