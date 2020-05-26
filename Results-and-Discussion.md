This page will keep track of the analyses done, the results obtained and an interpretation of these. The results that we obtain are not going to be exactly the same as on the paper, since the original data used took up a lot of space we are only using a subset of that one.  

---------

Basic analyses done (in the following order):
- Reads preprocessing: quality control & trimming -> FastQC/Trimmomatic
- Metagenome assembly -> Megahit
- Metagenome evaluation -> MetaQuast
- Binning -> Metabat
- Binning evaluation -> CheckM
- Annotation -> Prokka
- Mapping -> BWA
- Read counting -> HTSeq
- Phylogenetic placement -> Phylophlan

---------

## 1. Reads preprocessing

#### 1.1 Quality Control: FastQC [Script](https://github.com/crisims/GA/blob/master/commands/1_fastqc.sh)

FastQC will evaluate the quality of the starting data, before we perform any other analysis. So, we can have
an idea of what our reads look like and, if necessary, we could trim low quality parts. FastQC takes as input fastqc files and outputs a report with graphic representations of the reads [1]. The parameters used were:
- -f fastqc: format we are using.
- -t 2: number of threads. 
- -o /path: path for the output data.

------
#### Questions

- **What is the structure of a FASTQ file?** \
It is constituted by 4 lines each of them representing the sequence identifier, the sequence, the quality score identifier line and the quality score for the sequence (in ASCII characters). Example:\
	@SRR039902.sra.1 \
	GATAAGTGGCAAATATAACTATCGTATGCCGTCT \
	+SRR039902.sra.1 \
	IIIIIIIIIIIIIIIIIIIIIIIII3I0I<I4II \
The Quality Score (Q Score) of a base is an integer value representing the estimated probability of an error (the base being incorrect). If P is the error probability, then: P = 10-Q/10 Q = -10 log10(P).

If the data is paired, a second file is created with the reverse reads, containing the same headers in the same order. 

- **How is the quality of the data stored in the FASTQ files? How are paired reads identified?** \
Paired reads have the same filename and then and underscore indicating which pair. For example, SRR4342129_1 and 
SRR4342129_2 are paired reads. 

- **How is the quality of your data?** \
Check "Results:FastQC" section below.

- **What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?** \
We only find issues in the RNA data, since it is not trimmed, and this might be because it contains adaptors at the end of the sequence, which would be confirmed with the fastqc graph, since the quality decreases considerable towards the end of the sequence. 

--------
#### Results: FastQC

In this section we will be looking at the "Per base sequence quality" since, according the the FastQC manual it allows you to see if a subset of your sequences have universally low quality values.
* **DNA trimmed**:  \
All the reads seem to have a good quality, having all of them a quality score higher than 30, all of them are on the green area. 
![alt text](https://github.com/crisims/GA/raw/master/screenshots/Fastqc_dna_trimmed.png)

* **RNA untrimmed**: \
The RNA reads, on the other hand, some of them have quite low scores, reaching quality scores of 16. This might be due to overlapping of read clusters during the Illumina sequencing. So in this case it looks advisable to trim the data to try and improve its quality, we will do this with Trimmomatic, explained in the next section. 
\
![alt text](https://github.com/crisims/GA/raw/master/screenshots/Fastqc_rna_untrimmed.png)

------------
#### 1.2 Trimming: Trimmomatic [Script](https://github.com/crisims/GA/blob/master/commands/1.5_Trimmomatic.sh)

Trimmomatic is a fast, multithreaded command line tool that can be used to trim and crop Illumina (FASTQ) data, as well as to remove adapters. These adapters can be a real problem depending on the library preparation and downstream application, so it is better to remove them. Our data is paired-end Illumina reads, so we will be using the "pair-end mode" Trimmomatic offers, which takes as input two files and produces four output files (two paired and two unpaired) [2]. The parameters used were:
- PE: paired end mode.
- phred33: quality score. 
- ILLUMINACLIP:$TRIMMOMATIC_HOME/adapters/TruSeq3-PE.fa:2:30:10
- LEADING:3
- TRAILING:3
- SLIDINGWINDOW:4:30
- MINLEN:50

----
#### Questions:

- **How many reads have been discarded after trimming?** \
864.184 reads were discarded. 

- **How can this affect your future analyses and results?** \
Because the data is of better quality, it is expected to get more accurate results in the end. Even if we lose some information along the way, it will decrease the number of reads but will improve the degree of mappable reads.

- **How is the quality of your data after trimming?** \
All the sequences have a quality score higher than 30. Which is an improvement from the original results.

- **What do the LEADING, TRAILING and SLIDINGWINDOW options do?**  \
LEADING: removes bases from the beginning of a read if they are below a threshold quality set. \
TRAILING: removes bases from the end of a read if they are below a threshold quality set. \
SLIDING WINDOW: performs a sliding window trimming, cutting if the average quality within the window falls below the quality threshold.

#### Results: FastQC

* **RNA trimmed**: Per base sequence quality \
After trimming the RNA reads and repeating the FastQC on the trimmed reads, they seem to have improved their quality, now all of them have quality scores higher than 30. 
\
![alt text](https://github.com/crisims/GA/raw/master/screenshots/Fastqc_rna_trimmed.png)

----------

## 2. Metagenome assembly

#### Megahit: [Script](https://github.com/crisims/GA/blob/master/commands/2_megahit1.sh)

An assembler especially designed for large and complex metagenomics NGS reads [3]. For this software we input fastaq files and get as output fasta files, containing contigs. Megahit was run on the DNA data, SRR4342129 and SRR4342133. The parameters used were:
- --kmin-1pass
- --k-min 65
- --k-max 105
- --k-step 10

-------
#### Questions:

- **How many contigs do you expect? How many do you obtain?** \
In the article they used all the reads producing 28,080 contigs bigger than 3 kbp, in total 217,715,956 bp. But, because as we mentioned before, we are starting with a subset of the data, we cannot expect to obtain that many. So to calculate it the next command was run for both pairs:

grep -c ">" final.contigs1.fa
159944

grep -c ">" final.contigs2.fa
160003

cat final.contigs1.fa | grep -v ">" | awk 'length($0) > 3000' | wc -l
3019

cat final.contigs2.fa | grep -v ">" | awk 'length($0) > 3000' | wc -l
5621

So the total number of contigs is 319,947 and the number of contigs with a length bigger than 3kbp is 8,640.

- **What is the difference between a ‘contig’ and a ‘unitig’?** \
Contigs are segments of DNA that represent a DNA region when they are overlapped, contigs consist of one or more unitigs . Unitigs are a type of contig consistent with all the data: reads, overlaps and mate constraints. 

- **What is the difference between a ‘contig’ and a ‘scaffold’?** \
A scaffold is an ordered and oriented set of one or more contigs with distances assigned to the gaps between contigs. Each gap distance is computed from mate pairs that are anchored in neighbor contigs and span the gap.

- **What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?** \
A k-mer is a subsequence of length k contained inside a biological sequence. The structure of an assembly is highly based on the k-mer size. **Small k-mers** produce short contigs with lots of connections and **large k-mers** result in longer contigs with fewer connections. For this reason, the ideal k-mer size depends on the sequence length (in this case 50-101 pb), a good k-mer size for a sequence with 100 pb can be k-mer ~ 60 . Megahit can conduct the assembly multiple times with different k-mers, in this case we used k-min 65, and k-max 105. 

- **Can you see any other letter apart from AGTC in your assembly? If so, what are those**? \
I couldn't see any different characters than AGTC in my data, but if there were different characters does would represent an "ambiguous nucleotide", a gap or just "N" for any base. 

---------

## 2.5 Assembly evaluation

#### MetaQuast: [Script](https://github.com/crisims/GA/blob/master/commands/2.5_metaq.sh)

Evaluates how good a newly generated genome assembly is. It can work both with and without a reference genome to compare with, and accepts multiple assemblies [4]. The contigs produced during the assembly are compared to reference sequences. For this software we input fasta files and get as output fasta files as well as html reports on the data. 


--------
#### Questions:

- **What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)** \
N50: It is the amount of all contigs from this length to greater that can cover at least half of the assembly.
 N90: is the same concept but for the cover of the 90% of the assembly.

- **How does your assembly compare with the reference assembly? What can have caused the differences?** \
Our starting data is different, since we only have a small portion of what they used, the number of contigs that we have is inferior and the overall coverage is going to be less. 

- **Why do you think your assembly is better/worse than the public one?** \
I believe the public one is better as they are working with longer contigs and more data. 

- **When running metaQuast for a metagenome, it may happen that very few contigs map back to the reference genomes. Is this expected? Does that mean your assembly is bad? Why?** \
Metaquast uses a predefined number of databases, so it is possible that the reference genomes the tool used were not a good match for our assembly. This is to be expected since our samples contained uncultivated bacteria, meaning that possible genomes in our samples may not yet be available in public databases. So, it doesn't necessarily mean our assembly is bad. 

---------

#### Results from SRR4342133:

**Contigs sizes:**

![alt text](https://github.com/crisims/GA/raw/master/screenshots/Metaq_Contigs_stats.png)

As already mentioned before, in the reference paper they were working with more data and bigger contigs, and in the above table we can see how the vast majority of our contigs are have a length inferior to 1kbp.

**Contigs that map back to the reference genomes:**

![alt text](https://github.com/crisims/GA/raw/master/screenshots/Metaq_contigs_and_reference_genomes.png)

As we can see in the table above, not many of the reads mapped back to the genome. Some of our samples may not be in the databases that MetaQuast used during the analysis, so this results doesn't have to mean that our assembly is bad. 

------

## 3. Binning

#### Metabat: [Script](https://github.com/crisims/GA/blob/master/commands/3_metabat.sh)

After assembling reads, we have to distinguish the different organisms that are present in our sample. For this task, we used Metabat, a metagenome binning software which integrates empirical probabilistic distances of genome abundance and tetranucleotide frequency [5]. For this software we give as input fasta files and the output that we get are fasta files as well. Metabat formed 25 bins.

Before running Metabat the fasta files obtained from Megahit were concatenated.

-------
#### Questions:

- **Metabat uses information about the contig coverage and tetranucleotide frequency to classify contigs into bins. What are they? Why are they suitable features to use?** \
**Contig coverage** tells you how many reads on average were available for each base in a contig. If many reads were available to validate the nucleotide sequence in a contig, that means coverage is high. It can give you a good estimation of how much you can trust your contigs and therefore your assembly. \
**Tetranucleotide frequency** shows how often a certain order of four bases appears in a genome (e.g. AATG, GCGC). The deviance from the expected frequency of those small DNA fragments is often similar in closely related species and offers therefore a way to compare genomes without aligning them

- **Check how many contigs you have in your metagenome assembly. And look at how many contigs are in your bins. Do the numbers add up? Is this expected? What does it mean?** \
![alt text](https://github.com/crisims/GA/raw/master/screenshots/Results_megahit.png) 

| Sample | Contigs (Megahit) | Contigs (MetaBat) |
|--------|-------------------|-------------------|
| Result_pair1 SRR4342129 | 159944 | Total  |
| Result_pair2 SRR4342133 | 160003 |  10584  |

*There's only one result for Metabat since the files were concatenated. 

The number of contigs in the bins (10584) is a lot lower than the total number in the assembly (159944 + 160003). This is due to the filters used while running MetaBat. Many contigs were excluded mainly because of the minimum length of 2500 bp set by Metabat as default.

------------

## 4. Binning Evaluation

#### CheckM: [Script](https://github.com/crisims/GA/blob/master/commands/4_checkm.sh)

CheckM provides a set of tools for assessing the quality of genomes that is very useful when working with metagenomes. It gives you several basic statistics of the genomes/bins, calculates the estimated completeness and contamination, and gives you a rough taxonomic ID [6]. This software takes as input fasta files and as output we get report files. The parameters used were:
- -x fa: specifies format. 
- --reduced_tree

---------
#### Questions:

- **How does CheckM estimate completeness of your genomes? And the contamination values? Do you think this reflects the actual completeness and contamination of your genomes?** \
CheckM estimates the **genome completeness** looking at the number of marker sets, keeping in mind that only a portion a the marker set might be identified. **Genome contamination** is estimated from the number of multicopy marker genes identified in each marker set.\
These values might not reflect the reality since we are only using a limited set of genomes and marker genes to evaluate the bins and taking into account that some of the species haven't been sequenced previously.

- **What is the difference between the estimates of “contamination” and “heterogeneity”?** \
Heterogeneity is used to show how phylogenetically different the contamination samples are and it is calculated with only the multicopy marker genes that are above an amino acid threshold. Those marker pairs with very similar sequences we would assume that they come from very closely related organisms.

- **How precise are the taxonomic ID’s you initially got?** \
Except the root all of them contain at least the kingdom, some of them the class (Gammaproteobacteria, Actinobacteria).

- **Is it useful to have a rough ID of your assembled genome? Why?** \
Because we are working with metagenomes having a rough ID can be quite helpful to get to know the species composition. Even if we don't reach the species category information about the family is still valuable. Also, we will obtain more information when we compare our findings with the phylogenetic placement when we do Phylophlan.

---------

#### Results:

![alt text](https://github.com/crisims/GA/raw/master/screenshots/Results_checkm.png)

From CheckM we obtain a lot of parameters, as seen on the table above, but we want to focus specially on the completeness and contamination. These two features will give us an idea of the quality of the bin. So, for the next analyses instead of using all of the bins we only used those that have more less a low level of contamination and a high level of completeness. We drew the line at 11.11% of contamination, since the bin 1 had that level of contamination and a 46.94 of completeness, which for both parameters is not ideal but still is good enough. 
We can see that the only bins that had a contamination higher than 11% were the following: 1 2 3 6 8 9 14 17 18 19 20 21 22 23 24 25. And this bins are the ones we will use on the following analyses. 

---------

## 5. Functional Annotation

#### Prokka: [Script](https://github.com/crisims/GA/blob/master/commands/5_prokka.sh)

Prokka is a software pipeline that combines different tools for the annotation of prokaryotic genomes. It combines both structural and functional annotation by predicting and identifying genetic elements encoded in the genome [7]. This software takes as input fasta files and returns, among others gff files. The parameters used were:
- --kingdom: the default setting is bacteria, but in same cases it was specified to be archaea.
- --prefix: file name output.

-----------
#### Questions:

- **What types of features are detected by the software? Which ones are more reliable a priori?** \
The software gives information on contigs, bases, CDS, rRNA, tmRNA, tRNA, and repeat regions. The most reliable ones might be the RNAs since those are encoded by highly conserved regions, and would be less susceptible to change. We can see the results obtained in the following table:

![alt text](https://github.com/crisims/GA/raw/master/screenshots/Result_prokka.png)

- **Why is it more difficult to do the functional annotation in eukaryotic genomes?** \
Eukaryotic genomes, as opposed to prokaryotic, contain introns and exons, and a lot of repetitive sequences. These characteristics mean that for the eukaryotes we need to work to find the ORF, and since they go through alternative splicing you cannot predict the number of proteins based on the number of exons. Also, eukaryotes have variability in their upstream genomes. All of these make the annotation process a little more complicated. 

- **How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?** \
A gene is assigned the "hypothetical protein" tag when the software is not able to find a match for the gene function while comparing the gene sequence with other sequences of known function stored in the database. To solve this problem, you could try another annotation software or blast the "hypothetical protein" to other databases. \
![alt text](https://github.com/crisims/GA/raw/master/screenshots/Results_prokka_hyproteins.png)

- **How can you evaluate the quality of the obtained functional annotation?** \
You could always try another annotation software to see if the results are somewhat similar and therefore if they can be trusted. Also, the e-value should be kept in mind to evaluate how significant are the results, the lower the e-value the more significant the results are. 

- **How comparable are the results obtained from two different structural annotation softwares?** \
In our case, since we are working with a metagenome that has no reference genome, it would be complicated to compare the two softwares. Nevertheless, the comparison for other type of data is possible if the reference genome is annotated, and to do the comparison we would look at the number of tRNA or the matching start and end of CDSs, for example. 

-----------

## 6. Mapping + Post-mapping analyses
#### BWA/SAMtools: [Script Pair 37](https://github.com/crisims/GA/blob/master/commands/6_bwa_37_rna.sh)[ Script Pair 39](https://github.com/crisims/GA/blob/master/commands/6_bwa_39_rna.sh)
BWA is a package for mapping low-divergent sequences against a reference genome, as long as they do not contain an exon-intron structure. It will be extensively used across these labs to map reads against assembled genomes with different purposes [8]. 

The algorithm that we used was BWA-MEM, which is the latest, is generally recommended for high-quality queries as it is faster and more accurate. The BWA-MEM algorithm performs local alignment. It may produce multiple primary alignments for different part of a query sequence. This is a crucial feature for long sequences. However, some tools such as Picard’s markDuplicates does not work with split alignments [8]. 

Samtools is a set of utilities that manipulate alignments in the BAM format. It imports from and exports to the SAM (Sequence Alignment/Map) format, does sorting, merging and indexing, and allows to retrieve reads in any regions swiftly [9]. Parameters used:
- samtools view
- samtools sort
- samtools flagstag

This softwares will tells us how the genes are expressed in the different bins by mapping against the RNA reads. And because we are the RNA reads are from the oxic and hypoxic environments this will give us information on how the genes are expressed in different conditions.

--------
#### Questions:

- **What percentage of your reads map back to your contigs? Why do you think that is?** \
The results presented on the table were calculated using the "flagstag" parameter from samtools.  
![alt text](https://github.com/crisims/GA/raw/master/screenshots/Results_bwa.png)

The reads that are from the pair SRR4342137 are from the Oxic environment, while the reads from the pair SRR4342139 are from the Hypoxic environment. With this software we are able to see how the two environments will affect the protein activity. However, with just this data it is complicated to draw any relevant conclusions, we would need more statistical power. 

- **What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?** \
In eukaryotes the alternative splicing is going to get rid of the introns, which may cause an incorrect mapping. An issue that could affect both would be repeated sequences. I believe for both projects sequencing errors in RNA or DNA could be an issue.

- **What do you interpret from your read coverage differences across the genome?** \
The variation in the percentages of the bins can either be explained by a difference in transcription activity or the abundance of the bins. Without DNA Mapping in comparison it is not possible to say if the reads coverage difference comes from different DNA or relatively different RNA levels. 

- **What is the structure of a SAM file, and how does it relate to a BAM file?** \
SAM (Sequence Alignment Map) is a text based format composed by eleven fields, plus other optional fields, while BAM (Binary Alignment Map) is a binary format, both of them are used to store sequence data. SAM files are very heavy and that's why we transformed them to the BAM format, also the BAM format is easier to read by the human eye and easier to process by certain processing programs - such as awk, sed and python. [Click here](http://samtools.github.io/hts-specs/SAMv1.pdf) to see examples on how the structures look.

-----------

## 7. Read Counting
#### HTSeq: [Script](https://github.com/crisims/GA/blob/master/commands/7_htseq.sh)
After mapping RNA reads to a reference, you might want to know how many reads map to different genomic features (i. e. genes) or to a specific contig, for example. That’s an essential step for looking at the expression of particular genes and doing a differential expression analysis [10].

This analysis was only done on the bins that had a contamination level lower than 11%.

Parameters used:
- -f bam: format of the input. In our case BAM.
- -r pos: the alignment has been sorted by alignment position.
- -t CDS: feature type, which is CDS in the GFF-file (coding sequence).
- -i ID:  GFF-attribute which will be used as feature ID.
- -s no: whether the data is from a strand-specific assay. The default is yes, so we change it to no. 

Additionally, the sorted BAM-file as well as the GFF-file from the annotation were given as inputs. As Htseq will complain about nucleotide sequences being present in the GFF-file, those were removed simultaneously when running Htseq. Htseq was run twice for each bin, as one bin has t

---------
#### Questions:
- **What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?** \
The expressed genes were calculated with this [script](https://github.com/crisims/GA/blob/master/commands/calculating_expressed.py). Most of the genes are not expressed just by looking at it roughly. In bin 1 for example we obtained these results:

| Sample | Expressed genes | Unexpressed genes |
|--------|-------------------|-------------------|
| SRR4342137 | 160 (17.7%) | 740 (82%)  |
| SRR4342139 | 265 (29.3%) |  636 (70.6%)  |

Looking at the results from Bin 1 we could say that an average of about 23% genes are expressed both in the Oxi and Hypoxic conditions. However, the results vary vastly in between the different bins. 

- **In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data only from the read counts?** \
We can't make accurate interpretations since many of the protein that are highly expressed aren't identified by Prokka, and therefore the different bins can't be compared. The identified genes are present everywhere and don't let is infer conclusion about the metabolism.

--------
#### Results:

In the following table we can see the most expressed genes obtained from the bin 1 SRR4342139:
![alt text](https://github.com/crisims/GA/raw/master/screenshots/Results_htseq.png)


-------------

## 8. Phylogenetic placement
#### Phylophlan: [Script](https://github.com/crisims/GA/blob/master/commands/8_phylophlan.sh)
Is a computational pipeline for reconstructing highly accurate and resolved phylogenetic trees based on whole-genome sequence information. It is especially indicated for metagenomic analyses [11]. For this software the input is a genome file + fasta files, the output is a Newick Tree and a PhyloXML file. The parameters used were:
- -t: taxonomic predictions.
- --nproc: number of cores.

---------
#### Results:

This analysis was only done on the bins that had a contamination level lower than 11%. The tree obtained from PhylophlAn was put through the website ["Interactive Tree of Life"](https://itol.embl.de/), so we could get a graphic representation:

![alt text](https://github.com/crisims/GA/raw/master/screenshots/Results_phylophlan.png)

In this phylogeny tree, looking at the different bins that went through this software we chose the closest taxonomic ID to each of the bin, in some cases the same taxonomic ID was assigned to different bins, as we can see in the table below:
![alt text](https://github.com/crisims/GA/raw/master/screenshots/Results_phylophlan_2.png)

The species behind each taxonomic ID were extracted from the file ppafull.tax.tx inside the data folder created to run the software Phylophlan.

-------
#### Questions: 

- **How precise are the taxonomic ID’s you got? How could you improve them?** \
The taxonomic IDs obtained give us information up to the species classification, therefore the information is more precise than the results obtained from CheckM, that only gave information about the kingdom in the majority of the cases. This information could be improved using other databases that already exist and that are specially used for the assignment of taxonomic IDs, comparing the results of different databases for the same dataset can lead us to a consensus taxonomic ID and make the results more reliable. 

- **What are the implications of erroneous IDs to the analyses?** \
The assignment to a wrong taxon during phylogenetic placement could increase or decrease the predicted abundance of a species in further analysis of the DNA samples making assumptions of the composition of microbes possibly wrong, this could then lead to the wrong conclusion. For example, in this paper it could mean that microbes are "found" in the dead zone which would not actually be able to survive there.

----------

### REFERENCES

1. Babraham Bioinformatics - FastQC A Quality Control Tool for High Throughput Sequence Data. https://www.bioinformatics.babraham.ac.uk/projects/fastqc/.
2. USADELLAB.Org - Trimmomatic: A Flexible Read Trimming Tool for Illumina NGS Data. http://www.usadellab.org/cms/?page=trimmomatic.
3. MEGAHIT - Metagenomics. www.metagenomics.wiki, http://www.metagenomics.wiki/tools/assembly/megahit.
4. Mikheenko, Alla, et al. “MetaQUAST: Evaluation of Metagenome Assemblies.” Bioinformatics, vol. 32, no. 7, Apr. 2016, pp. 1088–90. DOI.org (Crossref), doi:10.1093/bioinformatics/btv697.
5. Berkeleylab / MetaBAT / Wiki / Home — Bitbucket. https://bitbucket.org/berkeleylab/metabat/wiki/Home.
6. “Ecogenomics/CheckM.” GitHub. github.com, https://github.com/Ecogenomics/CheckM.
7. Seemann, Torsten. Tseemann/Prokka. 2014. 2020. GitHub, https://github.com/tseemann/prokka.
8. Bwa. http://bio-bwa.sourceforge.net/bwa.shtml.
9. Samtools(1) Manual Page. https://pd3.github.io/www.htslib.org/doc/samtools-1.7.html. Accessed 22 May 2020.
10. Anders, Simon, et al. HTSeq - A Python Framework to Work with High-Throughput Sequencing Data. preprint, Bioinformatics, 20 Feb. 2014. DOI.org (Crossref), doi:10.1101/002824.
11. Biobakery / Biobakery / Wiki / Phylophlan — Bitbucket. https://bitbucket.org/biobakery/biobakery/wiki/phylophlan#rst-header-phylogenetic-tree-building-with-any-sets-of-genomes.