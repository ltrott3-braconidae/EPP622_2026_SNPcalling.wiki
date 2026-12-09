Stuff for test 3!!

Setup, because I'm not sure I had actually done this lab in class:
```
mkdir test_3
cd ../
cp -r ./module3_data /lustre/isaac24/proj/UTK0505/ltrott/test_3
#-r flag because I want to copy the whole directory into mine
#This one I travelled to where the CherBrave files I wanted were and then cp'd them to my test 3 directory
cp CherBrave3.* /lustre/isaac24/proj/UTK0505/ltrott/test_3

bcftools view -f PASS CherBrave3.vcf -O z -o CherBrave3.PASS.vcf.gz
tabix -f -p vcf CherBrave3.PASS.vcf.gz
```
Unfortunately things got complicated after this:
```
vep \
>     --input_file CherBrave3.PASS.vcf.gz \
>     --output_file CherBrave3.PASS.VEP.vcf.gz \
>     --vcf --compress_output bgzip --force_overwrite \
>     --fasta /lustre/isaac24/proj/UTK0505/module3_data/AppSpring_Hap1_Chr9.fasta \
>     --gff /lustre/isaac24/proj/UTK0505/module3_data/AppSpring_Hap1_Chr9.genes.sorted.gff3.gz \
>     --distance 1000 
Unknown option: compress_output
Unknown option: distance
ERROR: Failed to parse command-line flags
```
Because apparently I have to do everything the hard way and am easily confused when coding??!! And then Tabix would forget how to work when I tooled around with it further?? And then as it turns out I didn't need to do this anyways LOL.

Anyways, I nano'd this instead after copying the module3_data directory into my own (this is the same code from class with minor edits like username and directory changes):
```
#!/bin/bash
#SBATCH --job-name minimap2
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=08:00:00
#SBATCH --mem=60G
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=ltrott3@utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate svs

# Run minimap2 on two sequence sets
for FASTQ in /lustre/isaac24/proj/UTK0505/ltrott/module3_data/analyses/01_fastplong/*trimmed.fq.gz
do

  # The */ matches any text ending with a forward slash.
  SAMPLE="${FASTQ##*/}"
  # second, remove trimmed.fq.gz from the file name
  SAMPLE="${SAMPLE%.trimmed.fq.gz}"

  # minimap2 memory is based on index size; samtools is memory per thread

  minimap2 \
  -a -x map-hifi \
  -t 7 \
  /lustre/isaac24/proj/UTK0505/module3_data/AppSpring_Hap1_Chr9.fasta \
  $FASTQ \
  | samtools sort -@ 7 -m 6G -O BAM \
  -o $SAMPLE.bam

  samtools index $SAMPLE.bam
  samtools stats $SAMPLE.bam > $SAMPLE.stats.txt
  samtools coverage $SAMPLE.bam > $SAMPLE.coverage.txt
done
```
Plan is that after this finishes running I'll make a similar nano for the whole genome.
I later realized my organization is trash again, so I had so go back and remove an extra ./analyses directory bcause that directory was included in the module3_data I cp'd over. IDK I'm including stuff like this bcause I am also just trying to keep track of everything I've tried etc for myself. Sorry not sorry for the mess lol. 
```
rm -r analyses/
# -r flag to remove directory, not file
```
I also did this really cool thing where I copy/pasta'd the above minimap code and while I changed some to use the whole genome insted of chromosome 9, I forgot to change the name of the output so I kept accidentally overwriting my files repeatedly LOL. Anyways, heres what I used finally for the whole genome:
```
nano wholeg.sh

#!/bin/bash
#SBATCH --job-name minimapwholeg
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=08:00:00
#SBATCH --mem=60G
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=ltrott3@utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate svs

# Run minimap2 on two sequence sets
for FASTQ in /lustre/isaac24/proj/UTK0505/ltrott/test_3/module3_data/analyses/01_fastplong/*trimmed.fq.gz
do

  # The */ matches any text ending with a forward slash.
  SAMPLE="${FASTQ##*/}"
  # second, remove trimmed.fq.gz from the file name
  SAMPLE="${SAMPLE%.trimmed.fq.gz}"

  minimap2 \
  -a -x map-hifi \
  -t 7 \
  /lustre/isaac24/proj/UTK0505/ltrott/test_3/module3_data/reference_genome/AppSpring_1.0.0_Hap1.Chr.fasta \
  $FASTQ \
  | samtools sort -@ 7 -m 6G -O BAM \
  -o $SAMPLE.bam

  samtools index $SAMPLE.bam
  samtools stats $SAMPLE.bam > $SAMPLE.stats.wholenew.txt
  samtools coverage $SAMPLE.bam > $SAMPLE.coverage.wholenew.txt
done
``` 
In the future I am going to change the partition & qos to short, as that may actually run faster as apparently the wait is shorter than the campus partition etc.

So that worked and now I have a whole lotta files.
So now I think I'm doing this to call structural variants on my new bams with cutesv?: 
```
#!/bin/bash
#SBATCH --job-name cutesv
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=1:00:00
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=ltrott3@utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate svs

# Run cutesv on two sequence sets
for BAM in /lustre/isaac24/proj/UTK0505/ltrott/test_3/module3_data/analyses/02_minimap2/*bam
do
 # The */ matches any text ending with a forward slash.
  SAMPLE="${BAM##*/}"
  # second, remove .bam from the file name
  SAMPLE="${SAMPLE%.bam}"

  echo $SAMPLE

  # We need a working directory, separate for each sample, for cutesv
  mkdir -p ${SAMPLE}_workdir

  cuteSV \
  $BAM \
#Here I needed to add the correct directory to the file path- originally it was missing /reference_genome and I
#was getting a lot of errors, so fingers crossed everything works now
  /lustre/isaac24/proj/UTK0505/module3_data/reference_genome/AppSpring_1.0.0_Hap1.Chr.fasta \
  $SAMPLE.vcf \
  ${SAMPLE}_workdir \
  --max_cluster_bias_INS 1000 \
  --diff_ratio_merging_INS 0.9 \
  --max_cluster_bias_DEL 1000 \
  --diff_ratio_merging_DEL 0.5 \
  --genotype \
  --threads 8

done

```
Which is based on the cutesv.qsh that already existed in the module 3 data directory that I had copied over into my test 3 stuff. 
That failed, had an exit code 1 but I'm not entirely sure where the code went wrong.

I think that my file path for the reference genome was missing the /reference_genome directory, so I have added that to the cutesv.qsh script and am rerunning it. 

Hell yeah that was it. Although the working directory thing didnt seem to work the way I think it was supposed to? The directories were created but nothing is in them? But everything looks pretty good in the slurm-6759762.out file so I'm not sure what went wrong if anything? So I made an additional directory called tryagain, copied over the cutesv.qsh script, and then am rerunning it to see whats different as there are already a lot of files in the first directory.

Heres the file path for the vcf files- both appspring and cherbrave: /lustre/isaac24/proj/UTK0505/ltrott/test_3/module3_data/analyses/03_cutesv/tryagain

```
cat AppSpring2.vcf.stats.txt 
Len	Del	Dup	Inv	INS	TRA	UNK
0-50bp	3069	0	2	3152	0	0
50-100bp	2575	1	1	2275	0	0
100-1000bp	4090	38	12	2834	0	0
1000-10000bp	1440	116	23	1399	0	0
10000+bp	387	22	15	17	0	0

```



