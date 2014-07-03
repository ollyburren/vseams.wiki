# **VSEAMS**

**V** ariant **S** et **E** nrichment **A** nalysis using **M** ultivariate **S** ampling. 

## What is VSEAMS

VSEAMS is a pipeline for investigating whether a set of genes/genomic interval is enriched for genome wide association study (GWAS) p-values for a particular trait. Although classical gene set enrichment techniques are relevant the degree of correlation between single nucleotide polymorphisms (SNPs) due to linkage disequilibrium needs to be adjusted for. Many genome-wide techniques use underlying genotype datasets to adjust for this correlation, however this can be computationally expensive, requires access to raw genotype data and is unsuitable for certain types of analysis. VSEAMS attempts to fix all this and only requires access to the set of summary statistics for the GWAS of interest.

## How it works

Please take a look at our pre-publication manuscript for more details available [here](http://arxiv.org/abs/1404.4482).

## How to set up and install

VSEAMS is a pipeline that uses PERL to marshal files and submit and track sets of jobs on a computing grid. The heavy computational lifting is deferred to the R statistical environment. All dependencies that should be installed are detailed in  the [Dependencies](http://github.com/ollyburren/vseams/wiki/Dependencies) section of this wiki.

Once you have these dependencies you will need to create reference files that VSEAMS needs to run the process for doing this is detailed in the [Creating support files](http://github.com/ollyburren/vseams/wiki/Creating-support-files) section of this wiki.

Finally you can configure and run an analysis. The details of how to do this are found under the [Setting up a VSEAMS analysis](http://github.com/ollyburren/vseams/wiki/Setting-up-a-VSEAMS-analysis) section of this wiki.

## Help

If you need any help or have any questions please contact me. I'm actively working on developing the method as well as the implementation (with hindsight there are certain inefficiency that I would like to remove), however if you have any suggestions for improving this software please let me know.