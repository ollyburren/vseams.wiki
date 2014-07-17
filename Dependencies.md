## Required software

* perl v5.14.2
* R v3.1.0
* tabix (v0.2.6)

## Required Libraries

###PERL

Versions used are in parenthesis.

* Config::IniFiles (v2.82) http://search.cpan.org/~shlomif/Config-IniFiles-2.82/
* Term::ReadKey (v2.30) http://search.cpan.org/~jstowe/TermReadKey-2.30/
* File::Path (v2.08_01) http://search.cpan.org/~dland/File-Path-2.09/
* File::Temp (v0.22) http://search.cpan.org/~dagolden/File-Temp-0.2304/
* Data::Dumper (v2.130_02) http://search.cpan.org/~smueller/Data-Dumper-2.151/
* Scalar::Util (v1.23) http://search.cpan.org/~pevans/Scalar-List-Utils-1.39/

To install the latest versions of these modules in Ubuntu linux:

```
cpan Config::IniFiles Term::ReadKey File::Path  File::Temp Data::Dumper Scalar::Util
```

Further help with installing modules is available [here](http://www.cpan.org/modules/INSTALL.html).



##R (note some of these have dependencies)

###bioconductor packages

* biomaRt (v2.17.2)
* GenomicRanges (v1.12.4)
* rtracklayer (v1.20.2)
* snpStats(v1.10.0)

###CRAN

* corpcor (v1.6.6)
* data.table (v1.9.2)
* Matrix (v1.1-4)
* mvtnorm (v0.9-9995)
* wgsea (v1.7.2)

These can be installed within R as
```
> source("http://bioconductor.org/biocLite.R")
> biocLite(c("biomaRt","GenomicRanges","rtracklayer","snpStats"))
> install.packages(c("corpcor","data.table","Matrix","mvtnorm","wgsea"))
```

The R we used is:

	> sessionInfo()
	R version 3.1.0 (2014-04-10)
	Platform: x86_64-pc-linux-gnu (64-bit)
	
	locale:
	 [1] LC_CTYPE=en_GB.UTF-8       LC_NUMERIC=C              
	 [3] LC_TIME=en_GB.UTF-8        LC_COLLATE=en_GB.UTF-8    
	 [5] LC_MONETARY=en_GB.UTF-8    LC_MESSAGES=en_GB.UTF-8   
	 [7] LC_PAPER=en_GB.UTF-8       LC_NAME=C                 
	 [9] LC_ADDRESS=C               LC_TELEPHONE=C            
	[11] LC_MEASUREMENT=en_GB.UTF-8 LC_IDENTIFICATION=C       
	
	attached base packages:
	[1] splines   parallel  stats     graphics  grDevices utils     datasets 
	[8] methods   base     
	
	other attached packages:
	 [1] wgsea_1.7.2          snpStats_1.10.0      survival_2.37-4     
	 [4] rtracklayer_1.20.2   mvtnorm_0.9-9995     Matrix_1.1-4        
	 [7] GenomicRanges_1.12.4 IRanges_1.18.1       BiocGenerics_0.6.0  
	[10] data.table_1.9.2     corpcor_1.6.6        biomaRt_2.17.2      
	
	loaded via a namespace (and not attached):
	 [1] Biostrings_2.28.0 bitops_1.0-5      BSgenome_1.28.0   grid_3.1.0       
	 [5] lattice_0.20-29   plyr_1.8          RCurl_1.95-4.1    reshape2_1.2.2   
	 [9] Rsamtools_1.12.3  stats4_3.1.0      stringr_0.6.2     tools_3.1.0      
	[13] XML_3.96-1.1      zlibbioc_1.6.0   

## macd
macd is a simple perl interface to running a set of jobs on a compute farm, optimised for SGE but designed to be extensible. Get it from https://github.com/ollyburren/macd by 
```
git clone https://github.com/ollyburren/macd.git
```
There is an example config file at `macd/example/ini/example.cnf`.  *WHAT CHANGES SHOULD BE MADE? WHERE SHOULD IT GO?*