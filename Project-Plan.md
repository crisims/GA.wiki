###  What is the aim of your project? What question(s) do you want to answer with your research?
To study the metabolic roles of uncultivated bacterioplankton species in the northern Gulf of Mexico “Dead Zone”

### What types of data will you be handling? How much space do you need in order to store the data? (You might not know that in advance, but pay attention to this as you work and manage your available space!)

Type of biological data
Oxygen levels - says something about the organisms that live there. 
Metadata (“data about the data”) - what conditions the data (DNA/RNA) was collected under.. The biological data is a subset of the metadata.
They collected different samples with varying oxygen level (different DO concentration).

Type of sequence data
Metagenomic DNA and metatranscriptomic RNA?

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
|Analyses of activity| |DESeq2 (R library)| Variable|Alignment file + genomics features file (SAM and GFF3) |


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

### What is the time frame for your project? Can you define some time checkpoints for when you should have finished certain analyses? When do you need to have finished running all the softwares so you can start to analyze the data?

We have 2 months to do the project and we should meet the following deadlines.

![alt text](https://github.com/crisims/GA/raw/master/Deadlines.png "añsldjkf")


### Conclusions

Our results provide the first information on the likely potential function and activity of these taxa
during hypoxia in the shallow nGOM, and suggest novel roles for some of these groups that possibly reflect sublineage-specific adaptations. The results indicate active metabolism in all groups, including prevalent aerobic respiration, with concurrent expression of genes for nitrate reduction in SAR406 and SAR202, and
dissimilatory nitrite reduction to ammonia and sulfur reduction by SAR406.

We also report a variety of active heterotrophic carbon processing mechanisms, including degradation of complex carbohydrate compounds by SAR406, SAR202, ACD39, and PAUC34f.


SAR202
SAR406
MGII: an archaeal clade often found in marine and sedimentary environments. 
ACD39.
PAUC34f.

Subset of data: We’re only using some % of the total amount of reads.
We will therefore get slightly different results compared to the study. It will significantly reduce the running time. It will change the number of species a bit, and we will get less complete genomes.
