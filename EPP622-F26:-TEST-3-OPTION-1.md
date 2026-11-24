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
I later realized my organization is trash again, so I had so go back and remove an extra ./analyses directory bcause that directory was included in the module3_data I cp'd over. IDK I'm including stuff like this bcause I am also just trying to keep track of everything I've tried etc. Sorry not sorry for the mess lol. 
```
rm -r analyses/
# -r flag to remove directory, not file
```

