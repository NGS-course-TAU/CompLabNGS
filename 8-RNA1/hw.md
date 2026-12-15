# Lesson 8 exercise

In this exercise, you will perform the first part of a differential gene expression analysis. We want to compare expression profiles between the *S288C* and *RM11* yeast strains under optimal growth conditions.

We will start with RNA-seq reads, assess and filter their quality, map them to a reference genome, and evaluate the mapping results. Read counting and identification of differentially expressed genes will be covered in the next lesson.

The dataset contains six RNA-seq experiments (three replicates per strain), each with approximately 30 million reads. Because some steps take considerable time, you will work with a subsample from a single experiment. The full dataset will be prepared for the next lesson.

The file `S288C_RNA-seq_rep1_subsample.fq.gz` contains a subsample from one S288C experiment. Single-end (SE) sequencing was used, with reads originally 50 bp long.

**Important:** The Moodle quiz is graded automatically. Use the provided input files and the parameters specified below, and leave all other program parameters at their default values. Answer the questions on Moodle using the results of your own analysis.

## Download relevant tools

You can install the software needed for this exercise using Conda.

| Program | Purpose |
|---|---|
| `FastQC` | Assess RNA-seq read quality |
| `Trimmomatic` | Trim and filter reads |
| `STAR` | Map RNA-seq reads to the reference genome |
| `SAMtools` | Index BAM files |
| `IGV` | Visualize mapped reads and splice junctions |
| `Qualimap` | Assess RNA-seq mapping quality |

You have already installed `IGV` in lesson 5, so you do not need to install it again. You have also used `FastQC` and `Trimmomatic` in Lesson 3, and `SAMtools` in Lessons 5 and 6. You can reuse these programs in their existing Conda environments, switching environments as needed, or create a dedicated environment for this lesson. The latter is more convenient but uses additional disk space.

To create a new environment containing the five command-line programs:

```bash
conda create -n lesson8 -c conda-forge -c bioconda fastqc=0.12.1 trimmomatic=0.39 star=2.7.11b samtools=1.21 qualimap=2.3
conda activate lesson8
```

## Read quality filtering

Start by running `FastQC` on `S288C_RNA-seq_rep1_subsample.fq.gz` to assess the quality of the raw reads (refer to Lesson 3 if needed).

Use `Trimmomatic` in **single-end (SE) mode** to filter low-quality reads. To obtain comparable results, use the following trimming steps **in this order**:

```text
LEADING:3
TRAILING:3
SLIDINGWINDOW:4:15
MINLEN:30
```

- `LEADING:3`: Remove bases from the beginning of a read while their Phred quality scores are below 3.
- `TRAILING:3`: Remove bases from the end of a read while their Phred quality scores are below 3.
- `SLIDINGWINDOW:4:15`: Scan with a four-base sliding window; trim when the average Phred quality score in the window falls below 15.
- `MINLEN:30`: Discard reads shorter than 30 bp after trimming.

Rerun `FastQC` on the filtered reads to check the results.

**Q1: What percentage of reads were discarded during quality filtering (using the parameters `LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:30`)?**

## Read mapping with STAR

Next, map the filtered RNA-seq reads to the S288C reference genome using `STAR`.

### Build the STAR genome index

The reference genome (`S288C_reference_sequence_R64-2-1_20150113.fasta`) and annotation (`S288C_reference_annotation_proc.gtf`) are available in the `data` directory.

Create a directory called `S288C_reference_sequence_R64-2-1_20150113.STAR` and use `STAR` to generate the genome index in this directory. 
Look at the lesson slides and the [STAR manual](https://github.com/alexdobin/STAR/blob/master/doc/STARmanual.pdf) to build the command. It needs:
* the run mode for building an index (`--runMode`)
* the index directory (`--genomeDir`)
* the reference genome (`S288C_reference_sequence_R64-2-1_20150113.fasta`)
* the annotation in `GTF` format (`S288C_reference_annotation_proc.gtf`)

<b>Include these options:</b>

- `--sjdbGTFfile` to supply the GTF annotation and incorporate known splice junctions.
- `--genomeSAindexNbases 10` to accommodate the relatively small yeast genome.
- `--sjdbOverhang 49` because the original reads are 50 bp long (read length minus one). The trimmed reads may be shorter. Look at the manual for explanation.

**Q2: Which command correctly creates a STAR genome index using a reference FASTA file and a GTF annotation? Select the correct answer on Moodle.**

### Determine the maximum intron length

Before mapping, determine the maximum intron length. Most yeast genes do not contain introns, but some do. The annotation file `S288C_reference_annotation_proc.gff` contains `intron` features. Extract their lengths and sort them from largest to smallest using:

```bash
awk '$3 == "intron" {print $5 - $4 + 1}' S288C_reference_annotation_proc.gff | sort -nr | less
```

<b>Note:</b> GFF coordinates are 1-based and inclusive, so intron length is `end - start + 1`. Press `q` to exit `less`.

**Q3: What is the length of the longest annotated intron in the yeast genome? Report the top value printed by this command.**

### Map the reads

Run `STAR` again, this time to map the filtered reads using the index you created. Set `--alignIntronMax` to the maximum intron length from Q3 plus 20%, rounded up to the next whole number.

Also use `--outSAMtype BAM SortedByCoordinate`, to tell `STAR` to produce a sorted `BAM` output, and `--readFilesCommand zcat`, since the reads are gzipped:
```bash
STAR --genomeDir S288C_reference_sequence_R64-2-1_20150113.STAR --readFilesIn S288C_RNA-seq_rep1_subsample.clean.fq.gz --readFilesCommand zcat --alignIntronMax <X> --outSAMtype BAM SortedByCoordinate &
```

The run should take a few minutes, so we use `&` to send the command to the background.

While STAR runs, open `IGV` and load the reference genome and annotation.

When `STAR` is finished, you should see the output file `Aligned.sortedByCoord.out.bam` (unless you specified a different output prefix), and a summary of the run in `Log.final.out`.
  
Index the BAM file using `SAMtools`.

## Inspection of the mapping results

Load the BAM file into `IGV` and take some time to explore the read alignments. Pay particular attention to differences in read coverage between genes and intergenic regions, as well as variations in coverage along individual genes.

Here are four examples of yeast genes containing introns:

```text
YDL083C  YEL003W  YKL180W  YNL162W
```

You can enter a gene name in the IGV search box and press Enter to navigate to that gene. Examine coverage within introns and look for split reads spanning exon-exon junctions.

**Q4: Are there reads mapped to the intronic regions? Were the splice junctions detected correctly in these four genes? Select the best answer on Moodle.**

## Quality assessment with Qualimap

Finally, we’ll run `Qualimap` for a more systematic QA of the mapping.

Check the available options with:

```bash
qualimap rnaseq -h
```

Use the sorted `BAM` file as input. Since `Qualimap` can only take `gtf` (and not `gff`) files as genome annotations, you should use the file `S288C_reference_annotation_proc.gtf`:
```bash
qualimap rnaseq -bam Aligned.sortedByCoord.out.bam -gtf S288C_reference_annotation_proc.gtf
```
If `Qualimap` runs out of memory, add `--java-mem-size=4G`.

You’ll find the report under a new directory called `Aligned.sortedByCoord.out_rnaseq_qc`. Open the file `qualimapReport.html` with a web browser.

Make sure you understand the meaning of the different statistics. Use [the Qualimap manual](http://qualimap.conesalab.org/#id7) for details.


**Q5: Based on the *Strand specificity estimation* result, is this a strand-specific RNA-seq library? If yes, is it forward- or reverse-stranded? Select the correct answer on Moodle.**

Rerun `Qualimap` using `-p` with the library protocol indicated by your answer to Q5. Save this second report in a separate output directory to avoid overwriting the first report.

**Q6a: What percentage of the clean reads (the reads supplied to STAR) mapped to the genome? In STAR's `Log.final.out`, add *Uniquely mapped reads %* and *% of reads mapped to multiple loci*.**

**Q6b: In the Qualimap report from the run with `-p`, what percentage is reported as *exonic* under *Reads genomic origin*? This percentage is calculated among reads considered in that Qualimap classification; it is not the percentage of all reads supplied to STAR.**
