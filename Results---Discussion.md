This page will keep track of the analyses done, the results obtained and an interpretation of these. 

---------

Analyses done so far:
- Reads preprocessing: quality control & trimming -> FASTQC/Trimmomatic
- Metagenome assembly -> Megahit

---------

## 1. Reads preprocessing

#### Quality Control: FASTQC

It will check the quality of the short reads. 

- What is the structure of a FASTQ file?

	@SRR039902.sra.1 \
	GATAAGTGGCAAATATAACTATCGTATGCCGTCT \
	+SRR039902.sra.1 \
	IIIIIIIIIIIIIIIIIIIIIIIII3I0I<I4II 


- How is the quality of the data stored in the FASTQ files? How are paired reads identified?


- How is the quality of your data?


- What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?

--------
#### Results: FASTQC

* DNA trimmed: Per base sequence quality
\
![alt text](https://github.com/crisims/GA/raw/master/screenshots/Fastqc_dna_trimmed.png)

* RNA untrimmed: Per base sequence quality
\
![alt text](https://github.com/crisims/GA/raw/master/screenshots/Fastqc_rna_untrimmed.png)

------------
#### Quality Control: Trimmomatic

- How many reads have been discarded after trimming?
- How can this affect your future analyses and results?
- How is the quality of your data after trimming?
- What do the LEADING, TRAILING and SLIDINGWINDOW options do?

----------

## 2. Metagenome assembly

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
