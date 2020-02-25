Welcome to the FASTQuick wiki!

### Contents
- [FASTQuick Introduction](#fastquick-introduction)
- [Getting Help with FASTQuick](#getting-help-with-fastquick)
- [General Workflow of FASTQuick](#general-workflow-of-fastquick)
- [FASTQuick Setup](#fastquick-setup)
- [A short tutorial of FASTQuick](#a-short-tutorial-of-fastquick)
- [Advanced Topic](#advanced-topic)
- [FAQ](#faq)

### FASTQuick Introduction

Quality assessment of sequence data is so important that it lays the foundation for all the analyses carried out thereafter. But comprehensive assessment always requires fully dataset level reads mapping which takes up to hundreds hours for single moderate-depth human sample, hence fast sequencing speed and slow QC speed formed a bottleneck that delays timely feedback to avoid further waste of resource. FASTQuick addresses this problem.

Key Features:
* Collect Basic QC related information *rapidly*
	* Finish QC analysis hundreds times faster than existed tools.
	* Generate report of Alignment, Quality vs Cycle/Empirical Quality Correlation, Genotype Likelihood, Insert Size Distribution, GC distribution, Depth distribution, Pileup  
* Estimate possible extent of sample contamination
* Estimate population identity


FASTQuick incorporates the alignment, population identification, contamination estimation and variety of QC analysis tool. FASTQuick can run on a user's computer, on an instance in a compute cloud.

### Getting Help with FASTQuick
It’s a good place to report bugs and usage using github issues: [https://github.com/Griffan/FASTQuick/issues]
Alternatively, if you can’t get response or need emergent help, you can also email Fan via fanzhang@umich.edu
See also FASTQuick FAQs below. 

### Ultra-Fast Speed

Features comparison with other QC tools:

![](https://www.dropbox.com/s/dyq97dqewpziwj0/feature_comparison.jpg?raw=1)

Performance comparison with full-alignment based QC pipeline:

![](https://www.dropbox.com/s/uot4j05fazv1gq4/performance_comparison.jpg?raw=1)

### General Workflow of FASTQuick
 
![](https://www.dropbox.com/s/prp6dddgd08293j/workflow1.png?raw=1)
![](https://www.dropbox.com/s/cf13wiku57xodax/workflow2.png?raw=1)

### FASTQuick Setup

1 You can refer to [https://github.com/Griffan/FASTQuick] or [http://griffan.github.io/FASTQuick/] to download zip source code. 
Alternatively, you can directly use 
```
git clone https://github.com/Griffan/FASTQuick.git
``` 
to clone the GitHub repo, which is recommended for the reason that you can easily update with new patches and it is library dependency-free.

2 Enter the top level or source directory, type:

git clone https://github.com/Griffan/FASTQuick.git

mkdir build

cd build

cmake ..

make

If no error prompted at the end of compiling output on your screen, you can now use example files for a test run.

3 Enter the example directory, type

```
sh run.test.sh
``` 
or
```
bash run.test.sh
```

If everything goes right, you would see ‘All tests finished successfully.’


### A short tutorial of FASTQuick
We have prepared an example directory and a resource directory in the top-level source code directory. After the ‘make’ step, you can enter the example directory for test run.
Before we start, we need several database files. You can either use the ones we prepared in **resource directory** or you can download them from following links:

[1000 genome hg19 reference]
(ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/phase2_reference_assembly_sequence/hs37d5.fa.gz)

[dbSNP Variant Sites]
(ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp//technical/reference/dbsnp132_20101103.vcf.gz)

[1000 genome strict mask region]
(ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/release/20130502/supporting/accessible_genome_masks/20141020.strict_mask.whole_genome.bed)


**1	Build index** 

Assuming we are now in example directory, we can build index by:
```
src/FASTQuick index --siteVCF hapmap.vcf --dbsnpVCF dbsnp.vcf.gz  --ref hs37d5.fa --mask 20141007.all.strict_mask.fasta --out_prefix NA12878
```
This would generate a bunch of index files starting with prefix “NA12878.FASTQuick.fa”, these files include:
```
NA12878.FASTQuick.fa.bed
NA12878.FASTQuick.fa.fai
NA12878.FASTQuick.fa.rbwt
NA12878.FASTQuick.fa.rpac
NA12878.FASTQuick.fa.SelectedSite.vcf.gz
NA12878.FASTQuick.fa.amb
NA12878.FASTQuick.fa.bwt
NA12878.FASTQuick.fa.gc
NA12878.FASTQuick.fa.rsa
NA12878.FASTQuick.fa.SelectedSite.vcf.gz.tbi
NA12878.FASTQuick.fa.ann
NA12878.FASTQuick.fa.dpSNP.subset.vcf
NA12878.FASTQuick.fa.pac
NA12878.FASTQuick.fa.rollhash
NA12878.FASTQuick.fa.sa
```
These files could be reused once your have generated.

**2	Summarize basic statistics** 

Next, we can type:

```
src/FASTQuick align  --index_prefix NA12878 --fq_list NA12878.fq.list --out_prefix NA12878_output
```

This would generate files that you needed for analysis, including:
```
NA12878_output.Bam
NA12878_output.EmpCycleDist
NA12878_output.GCDist
NA12878_output.InsertSizeTable
NA12878_output.Pileup.gz
NA12878_output.SexChromInfo
NA12878_output.DepthDist
NA12878_output.EmpRepDist
NA12878_output.RawInsertSizeDist
NA12878_output.AdjustedInsertSizeDist
NA12878_output.Likelihood
NA12878_output.Pileup.gz.tbi
NA12878_output.Summary
```
Most of these files’ names are self-explanatory, and later we would generate a graphical report to help you better understand these results.

**3	Estimate genetic ancestry and contamination**

Next, to estimate this sample’s population identity, we can type
```
src/FASTQuick pop+con --SVDPrefix resource/hapmap_3.3.b37.dat --Pileup NA12878.Pileup.gz

```
After it finishes, FASTQuick will print estimated PC coordinates and contamination level:

```
Estimation from OptimizeHeter:
Contaminating Sample PC1:-0.623602      PC2:0.57292
Intended Sample  PC1:-0.036304  PC2:0.0200112
Alpha:0.0013662
```

The PC values are used to visualize genetic ancestry in 1000 genome reference panel.

The Alpha value indicates the estimated contamination level.

**5	Generate genetic ancestry report**

We also provide a set of auxiliary tools to visualize these results. You can find them in bin/ directory.
```
Rscript $(FASTQUICK_HOME)/bin/RPlotScript.R <FASTQuick align out_prefix>  <SVDPrefix> <FASTQuickInstallDir>
```
This would generate a figure looks like this:
 
![](https://www.dropbox.com/s/mmpbdfnn97znaws/pc1_2.png?raw=1)

However, the recommended way is to use bin/FASTQuick.sh to do a one-stop analysis, which will generate all the results listed above automatically.

### FAQ