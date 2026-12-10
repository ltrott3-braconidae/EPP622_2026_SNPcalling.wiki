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
I was having problems as I had added the ./index_star before some of the files as per the script provided by the Ryan files, however I was already in that directory so it was causing fatal errors! I am pleased with myself for figuring it out!