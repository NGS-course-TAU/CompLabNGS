# Lesson 6 exercise

In this exercise we will detect variants between the wine yeast *RM11* and the reference genome of the *S288C* strain. We’ll call short variants using `bcftools` and then visualize and filter the results. Then we’ll try to detect structural variants based on short read data, using `Manta-SV`. Finally, we’ll call variants with `GATK` and compare the results to `bcftools`.

**Important:** the Moodle quiz for this exercise is graded automatically. To get the expected answers, use the input files, software versions and parameters given below. Do **not** use your own `BAM` file from the previous HW assignment, and keep all parameters that are not mentioned at their default values.

**Note: Some questions have more than one correct answer. These questions say "Select all correct answers". For them, select every answer you think is correct. For all other questions, select the one best answer.**

### Download relevant tools

You can download all needed software for today's exercise using conda. `Manta` runs on Python 2, so it needs its own environment.

```bash
conda create -n lesson6 -c conda-forge -c bioconda samtools bcftools=1.19 gatk4=4.6.2.0
conda create -n manta -c conda-forge -c bioconda manta=1.6.0
```
Activate the `lesson6` environment for Parts I and III, and the `manta` environment for Part II:
```bash
conda activate lesson6
```

### Download the data

Download the following files from the [data](https://github.com/NGS-course-TAU/CompLabNGS/tree/main/6-VariantCalling/data) directory:
* **S288C_reference_sequence_R64-2-1_20150113.fasta** - the *S288C* reference genome
* **SRR1569760_vs_S288C.HQ.sort.bam** - high-quality, sorted mappings of the *RM11* reads
* **SRR1569760_vs_S288C.HQ.sort.bam.bai** - the `BAM` index

Note: the `BAM` file is large (~160 MB). Download it using the **Download raw file** button. Make sure the file you downloaded is 160,763,052 bytes (use `ls -l`) and not a small text file of a few hundred bytes.

## Part I - short variant calling

First, index the reference genome using the `samtools faidx` command.

#### Q0: What does it mean to index a FASTA file?

Use `bcftools mpileup`, followed by `bcftools call`, to create variant calls from the high-quality `BAM` file. You can pipe the output of `bcftools mpileup` directly into `bcftools call`.
* To save on run time, we’ll only call variants on one of the yeast chromosomes. Use `-r ChrII` in `bcftools mpileup` to limit the search to the second chromosome of the yeast genome.
* In `bcftools call`, use the multiallelic caller (`-m`) and output variant sites only (`-v`).

While you’re waiting for the calling process to complete, let’s prepare an `IGV` session for visualizing the results. Open `IGV`. Make sure the *S288C* reference genome is loaded (download and load it if needed) and then load the high-quality `BAM` file (`File → Load from file`). Once the file is loaded, select *ChrII* and zoom in on some region until you see the read mappings.

Try identifying positions where you think variants between the *RM11* sequence and the reference might exist, based on read mapping. Mark the selected regions by clicking the `define region of interest` button and then clicking the borders of the regions. This is a useful feature that allows you to easily come back to these regions later.

#### Q1a: Which read mapping patterns in `IGV` indicate a variant, and what type of variant does each pattern show?

#### Q1b: Go to position ChrII:393,340. Which type of variant is there?

#### Q1c: Take a screenshot of `IGV` at ChrII:393,340, zoomed in so the individual reads and the variant are visible, and upload it to Moodle (PNG, JPG or PDF).

When you’re done exploring, save the `IGV` session by choosing `File → Save session` and save it to your directory.

Go back to your terminal and look at the `VCF` file with variant calls.

#### Q2: How many variants were detected?
##### Hint: header lines in a `VCF` file start with `#`.

Load the `VCF` file into your `IGV` session (`File → Load from file`). Click `Regions → Region Navigator` and zoom to each of the saved regions.

#### Q3: Were the variants detected as you expected?

Filter the variants to create a high-quality variant set, only containing calls with variant quality `QUAL >= 30` and read depth `INFO/DP >= 10` (use `bcftools view -i`).

#### Q4a: How many variants are left?

#### Q4b: What is the average variant frequency? Give it as "one variant every N bp", where N = chromosome size / number of high-quality variants, rounded to the nearest whole number (hint: use `IGV` or the `.fai` file to find the size of chromosome 2).

## Part II - structural variant calling

Activate the `manta` environment and create the `Manta-SV` configuration by running:
```bash
configManta.py --bam <HQ sorted bam> --referenceFasta S288C_reference_sequence_R64-2-1_20150113.fasta --runDir Manta
```
Replace `<HQ sorted bam>` with the high-quality `BAM` file.

Follow the instructions printed to the screen to run the analysis.

The main output can be found in **Manta/results/variants/diploidSV.vcf.gz**

View the file using `zless`. The [`Manta-SV` user guide](https://github.com/Illumina/manta/blob/master/docs/userGuide/README.md#manta-vcf-interpretation) explains the specifics of the software’s output.

Note that `Manta` looks for SVs on **all** chromosomes, not only on *ChrII*. When counting, count **all** records, whatever their `FILTER` value (not only `PASS`).

#### Q5a: How many SVs were found in total, in the whole genome?

#### Q5b: How many of them are on chromosome 2 (*ChrII*)?

#### Q5c: In the whole genome, how many of the SVs are deletions? (hint: use the `SVTYPE` ID)

Load **diploidSV.vcf.gz** to `IGV` and go to ChrII:35845-36221.

#### Q6: What type of SV is this? Do the read mappings support this SV?

## Part III - variant calling with `GATK`

`GATK` is a popular tool for variant calling. It is a bit more complicated to use than `bcftools`, but it is also more powerful. We will use `GATK` to call variants on the same `BAM` file we used for `bcftools` variant calling. We'll need to prepare the `BAM` file for `GATK` by adding read group information to it.

Activate the `lesson6` environment again, and add read group information to the `BAM` file by running:
```bash
gatk AddOrReplaceReadGroups -I <HQ sorted bam> -O <.bam file with read group> -LB READS -PL ILLUMINA -PU 1 -SM SRR1569760 --CREATE_INDEX
```

`GATK` also requires a dictionary file alongside the fasta reference. What is the purpose of this file?

Create a dict file for the reference using `gatk CreateSequenceDictionary`. The dict file must be in the same directory as the fasta, with the same name and a `.dict` extension (e.g. **S288C_reference_sequence_R64-2-1_20150113.dict**).

Now use the `BAM` file with read groups to run `GATK`’s `HaplotypeCaller` on chromosome 2 only:
```bash
gatk HaplotypeCaller -R <ref fasta> -I <bam with read groups> -O <output vcf> -L ChrII
```

Filter the output `VCF` with the same criteria you used for `bcftools` (`QUAL >= 30` and `INFO/DP >= 10`).
##### Note: write the depth as `INFO/DP`. The `GATK` `VCF` also has a per-sample `DP` field, so a plain `DP` is ambiguous.

#### Q7: How many variants are left after filtration?

Load the high-quality `GATK` `VCF` to `IGV`, next to the high-quality `bcftools` `VCF`.

#### Q8: Are the results similar to the results of `bcftools`?
