###  What is the aim of your project? What question(s) do you want to answer with your research?
To study the metabolic roles of uncultivated bacterioplankton species in the northern Gulf of Mexico “Dead Zone”

### What types of data will you be handling? How much space do you need in order to store the data? (You might not know that in advance, but pay attention to this as you work and manage your available space!)

Type of biological data:
Oxygen levels - says something about the organisms that live there. 
Metadata (“data about the data”) - what conditions the data (DNA/RNA) was collected under.. The biological data is a subset of the metadata.
They collected different samples with varying oxygen levels (different DO concentration).

Type of sequenced data:
Metagenomic DNA and metatranscriptomic RNA

### How will you organize your data?
Probably with an Excel spreadsheet, making sure we follow some rules to make it easy to read, for example, writing one sample per row, not using spaces, etc. 

### Most relevant analyses? What type of analyses will you perform in order to answer these questions? And in which order? Which softwares will you use? Are there any time bottlenecks? If so, can you identify any analyses that will require longer times?
Most important step - construction of genomes
Most important analysis - annotation of genes and metabolic construction

Main analyses included in the paper:
* Metagenomic assembly
* Binning of assembly
* Phylogenetic placement of bins
* RNA expression analysis of assembled genomes

Basic analyses that we should do:
1. Metagenome assembly.
1. Binning.
1. Quality check of assembly and bins (Assembly evaluation).
1. Functional annotation
1. Basic phylogenetic placement of bins (Taxonomic ID).
1. Reads preprocessing: trimming + quality check (before and after)
1. Analysis of activity (expression level) of different bins.


|Analysis        | Type          | Software           | Running time        | Data in        |Data out |
|----------------|---------------|--------------------|---------------------|----------------|---------|
|Reads Quality Control|Illumina|FastQC|~15 min (UPPMAX)|fastq|HTML report(not changing any data)|
|Metagenome assembly|Metagenomics|Megahit|~6 hours (2 cores)|fastq|fasta|
|Binning|Metagenomics|Metabat|<30 min (2 cores)|fasta|fasta|
|Quality check of assembly and bins|Fasta sequences|CheckM,Quast|2 hours or 45 mins(2 cores)|fasta|report-files|
|Functional annotation|Bacteria|Prokka|~1 hours (2 cores)|fasta|Annotations in GFF3 format + other standards-compliant output files|
|Basic phylogenetic placement to bins|Protein sequences|PhyloPhlan|~6 hours (2 cores)|genome file + multifasta (.faa)|Newick tree file + PhyloXML file|
|Reads preprocessing|Illumina|Trimmomatic| | |
|Mapping/Aligner|(DNA &) Bacterial RNA|BWA|~ 4-6 h (2 cores)|fasta/fastq|Alignment in SAM format|
|Analyses of activity|  |BWA/HTSeq| ~4-6 hours (using 2 cores)| fasta/fastq & SAM | SAM + Result files|


### Softwares and their tutorials:
* [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
* [Megahit](https://github.com/voutcn/megahit)
* [Metabat](https://bitbucket.org/berkeleylab/metabat/wiki/Home)
* [CheckM](https://github.com/Ecogenomics/CheckM/wiki/Quick-Start)
* [Quast](http://quast.sourceforge.net/docs/manual.html)
* [Prokka](https://github.com/tseemann/prokka#invoking-prokka)
* [PhyloPhlan](https://bitbucket.org/biobakery/biobakery/wiki/phylophlan#rst-header-phylogenetic-tree-building-with-any-sets-of-genomes)
* [Trimmomatic](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf)
* [BWA](http://bio-bwa.sourceforge.net/bwa.shtml)

### Data Organization
This is the structure that I plan to follow to keep the data organized:


![alt text](https://github.com/crisims/GA/raw/master/screenshots/Data_organization.png)



### What is the time frame for your project? Can you define some time checkpoints for when you should have finished certain analyses? When do you need to have finished running all the softwares so you can start to analyze the data?

We have 2 months to do the project and we should meet the following deadlines.

![alt text](https://github.com/crisims/GA/raw/master/screenshots/Deadlines2.png)

