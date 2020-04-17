This page will keep track of the analyses done, the results obtained and an interpretation of these. 

---------

Analyses done so far:
- Reads preprocessing: quality control & trimming -> FASTQC/Trimmomatic
- Metagenome assembly -> Megahit
- Metagenome evaluation -> MetaQuast

---------

## 1. Reads preprocessing

#### 1.1 Quality Control: FASTQC

FASTQC will evaluate the quality of our starting data, before we perform any other analysis. So, we can have
an idea of what our reads look like and, if necessary, we could trim low quality parts. FASTQC takes as input fastqc files and outputs a report with graphic representations of the reads. [Script](https://github.com/crisims/GA/blob/master/commands/1_fastqc.sh)

- **What is the structure of a FASTQ file?** \
It's constituted by 4 lines each of them representing the sequence identifier, the sequence, the quality score identifier line and the quality score. Example:\
	@SRR039902.sra.1 \
	GATAAGTGGCAAATATAACTATCGTATGCCGTCT \
	+SRR039902.sra.1 \
	IIIIIIIIIIIIIIIIIIIIIIIII3I0I<I4II 


- How is the quality of the data stored in the FASTQ files? How are paired reads identified?


- How is the quality of your data?


- **What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?** \
We only find issues in the RNA data, since it's not trimmed, and this might be because it contains adaptors at the end of the sequence, which would be confirmed with the fastqc graph, since the quality decreases considerable towards the end of the sequence. 

--------
#### Results: FASTQC

* **DNA trimmed**: Per base sequence quality \
All the reads seem to have a good quality, having all of them a quality score higher than 30.
\ 
![alt text](https://github.com/crisims/GA/raw/master/screenshots/Fastqc_dna_trimmed.png)

* **RNA untrimmed**: Per base sequence quality \
The RNA reads on the other hand, some of them have quite low scores, reaching quality scores of 16. So in this case it looks advisable to trim the data. 
\
![alt text](https://github.com/crisims/GA/raw/master/screenshots/Fastqc_rna_untrimmed.png)

------------
#### 1.2 Trimming: Trimmomatic

Trimmomatic is a fast, multithreaded command line tool that can be used to trim and crop Illumina (FASTQ) data as well as to remove adapters. These adapters can pose a real problem depending on the library preparation and downstream application. [Script](https://github.com/crisims/GA/blob/master/commands/1.5_Trimmomatic.sh)

- How many reads have been discarded after trimming?
- How can this affect your future analyses and results?
- How is the quality of your data after trimming?
- What do the LEADING, TRAILING and SLIDINGWINDOW options do?
\
#### Results: FASTQC

* **RNA trimmed**: Per base sequence quality \
After trimming the RNA reads seem to have improved their quality, now all of them have quality scores higher than 30. 
\
![alt text](https://github.com/crisims/GA/raw/master/screenshots/Fastqc_rna_trimmed.png)

----------

## 2. Metagenome assembly

#### Megahit

An assembler especially designed for large and complex metagenomics NGS reads. [Script](https://github.com/crisims/GA/blob/master/commands/2_megahit1.sh)


- What information can you get from the plots and reports given by the assembler (if you get any)?
- What intermediate steps generate informative output about the assembly?
- How many contigs do you expect? How many do you obtain?
- What is the difference between a ‘contig’ and a ‘unitig’?
- What is the difference between a ‘contig’ and a ‘scaffold’?
- What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?
- Some assemblers can include a read-correction step before doing the assembly. What is this step doing?
- How different do different assemblers perform for the same data?
- Can you see any other letter appart from AGTC in your assembly? If so, what are those?


---------

## 2.5 Assembly evaluation

#### MetaQuast

Evaluates how good a newly generated genome assembly is. It can work both with and without a reference genome to compare with, and accepts multiple assemblies. [Script](https://github.com/crisims/GA/blob/master/commands/2.5_metaq.sh)

- What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)
- How does your assembly compare with the reference assembly? What can have caused the differences?
- Why do you think your assembly is better/worse than the public one?
- When running metaQuast for a metagenome, it may happen that very few contigs map back to the reference genomes.
- Is this expected?
- Does that mean your assembly is bad? Why?