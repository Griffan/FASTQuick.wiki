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
Alignment step comparison:

![](https://www.dropbox.com/s/ndmt8157prb7fi6/97C82A09-481C-4B83-ACAC-33F63169A274.png?raw=1)

Whole process comparison:

![](https://www.dropbox.com/s/i487nvpsv3crt6r/Table2.2RunningTImeForWiki.png?raw=1)

### General Workflow of FASTQuick
 
![](https://www.dropbox.com/s/prp6dddgd08293j/workflow1.png?raw=1)
![](https://www.dropbox.com/s/cf13wiku57xodax/workflow2.png?raw=1)

### FASTQuick Setup

1 You can refer to [https://github.com/Griffan/FASTQuick] or [http://griffan.github.io/FASTQuick/] to download zip source code. 
Alternatively, you can directly use 
```
git clone https://github.com/Griffan/FASTQuick.git
``` 
to recursively clone the github repo, which is recommended for the reason that you can easily update with new patches and it is library dependency free.

2 Enter the top level or source directory, type:

git clone https://github.com/Griffan/FASTQuick.git

mkdir build

cd build

cmake ..

make

(required libraries):http://www.htslib.org/doc/tabix.html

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
Also, if you are trying to wrap your self a one-stop script to run all the steps, you just need to wrap up them one by one like this test run shell script did.


### A short tutorial of FASTQuick
We have prepared an example directory and a resource directory for you in the top level source code directory. After you’ve done ‘make’ step, you can enter example directory for test run.
Before we start, we need several database files. You can either use the ones we prepared in **resource directory** or you can down load from following links(could use `wget url`):

[1000 genome hg19 reference]
(ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/phase2_reference_assembly_sequence/hs37d5.fa.gz)

[dbSNP Variant Sites]
(ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp//technical/reference/dbsnp132_20101103.vcf.gz)

[repeat mask region]
(ftp://hgdownload.cse.ucsc.edu//apache/htdocs/goldenPath/hg19/bigZips/chromFaMasked.tar.gz)


**1	Build index** 

Since we are now in example directory, we type:
```
src/FASTQuick index --siteVCF hapmap.vcf --dbsnpVCF dbsnp.vcf.gz  --ref hs37d5.fa --mask 20141007.all.strict_mask.fasta --out_prefix NA12878
```
This would generate a bunch of index files starting with prefix “NA12878_reduced_ref”, these files include:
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
NA12878_output.bam
NA12878_output.EmpCycleDist
NA12878_output.GCDist
NA12878_output.InsertSizeTable
NA12878_output.Pileup.gz
NA12878_output.SexChromInfo
NA12878_output.DepthDist
NA12878_output.EmpRepDist
NA12878_output.RawInsertSizeDist
NA12878_output.AdjustedInsertSizeDist
NA12878_output.likelihood
NA12878_output.Pileup.gz.tbi
NA12878_output.summary
```
Most of these files’ names are self-explanatory, and later we would generate a graphical report to help you better understand these result.

**3	Estimate population identity**

Next, to estimate this sample’s population identity, we can type
```
src/FASTQuick pop --SVDPrefix resource/hapmap_3.3.b37.dat --Pileup NA12878.Pileup.gz

```
After it finishes, it would print estimated PC coordinates, PC1, PC2 into stdout, like this:

```
PCs in OptimizaLLK():
	PC1:0.153434		PC2:-0.0789454
```

These two values are shown in `stdout` and are useful when visualizing the distance of this sample from populations in step 5.

**4	Estimate possible sample contamination**

For this step, you need to specify the prefix of your:1. SVD matrices prefix; 2. step two pileup result:

```
src/FASTQuick con --SVDPrefix resource/hapmap.dat --Pileup NA12878_output.Pileup.gz --Out test

```

This would generate the mixing status at the end of stdout output. The value following fMix is the estimated contamination level.

**5	Generate genetic ancestry report**

We also provide a set of auxiliary tools to visualize these results. You can find them in bin/ directory.
```
perl bin/PCA.plot.pl NA12878_test 0.153434 -0.0789454
```
This would generate a figure looks like this:
 
![](https://www.dropbox.com/s/2xs8uui8qisz7tt/PCA.png?raw=1)
Note:this is not a picture for the command we just typed, I will replace this one soon.

Also, in order to give a brief summary of information generated by step 2, you can type 
```
bin/RPlotScript.R [step 2 output prefix]
```
to generate summary report of most of the statistics.


### Advanced Topic

1	Generate you own selected sites. 

Under certain circumstances, you would probably want to use your own selected variant sites. We also provide you tools in bin directory. If you want to generate randomly selected variant sites, it's recommended that you shuffle the input hapmap vcf file by using linux shuff command.

2      Generate population identity estimation matrices.

The script bin/generate_new_matrix.sh is designed to generate everything you need to replace what you have now in the resource directory. For further details, you may refer the readme of the script: generate_new_matrix.sh


### FAQ