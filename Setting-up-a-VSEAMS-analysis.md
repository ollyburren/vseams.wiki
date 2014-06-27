### Preparing GWAS summary stats

GWAS sumary statistic files should be in zero based [bed format](http://genome.ucsc.edu/FAQ/FAQformat.html#format1), although only the first 4 columns are of importance.
Here is an example

    chr1	175664944	175664945	rs1155911	0.358187454859008
    chr1	119496578	119496579	rs1155949	0.760970032399722
    chr1	217020294	217020295	rs1156007	0.681533724626149
    chr1	78851271	78851272	rs1156031	0.343285772983744
    chr1	92442694	92442695	rs1156281	0.347979470318561

### Preparing Gene list (Region set file)

Most analysis will involve looking for enrichment of associated SNPs in or around a set of genes. For a simple analysis this will involve a test and control set which are defined in a tab delimited file thus.

     ENSG00000154319 mytestset
     ENSG00000108506 mytestset
     ...
     ENSG00000154310 mycontrolset
     ENSG00000314320 mycontrolset
     ...
Of course mytestset and mycontrolset can be whatever you would like and multiple test and control sets can be defined in a file.

Alternatively if you are interested in genomic intervals rather than gene annotations you can supply a bedfile thus.

	chr1	113863086	114527968	mytestset	0
	chr1	206802439	207032751	mytestset.test	0
	chr1	2406886	2785671	mycontrolset	0
	chr1	7738179	8206130	mycontrolset	0

### Preparing ini file

All VSEAMS analysis is configured within an ini file, this is because there are many parameters that can be altered. It has a benefit that all of the parameters for an experiment are stored for future reference. A template ini file is provided [here](http://github.com/ollyburren/vseams/blob/master/ini/default.ini) which should detail what all of the settings do. However there is a discussion below on what needs to be altered for a simple VSEAMS run.

### File dependencies

1. base_dir - set this to a path that will hold all your VSEAMS analysis, it will get quite large so a good suggestion is some scratch space if you have some available. Once set it probably won't change much for other analysis.
2. name - set this to a name for your analysis. It becomes a sub_dir under base_dir that holds all analysis.
3. sigma_cache_dir - set this to a location with a large amount of disk space. VSEAMS caches sigma generation so that it can be used for alternative analysis.
4. ld_index_file - set this to the path of the index file generated after having run through the 'Creating support file' [section](http://github.com/ollyburren/vseams/wiki/Creating-support-files).
5.  datasets - add a list of the GWAS datasets you wish to interrogate (Preparing GWAS summary stats above). It's colon separated with the first field being a label for the dataset e.g.
`myinteresinggwas:/pathto/interestinggwas/gwas.bed`
6. region_set_file - this is a path to the file described above in Preparing Gene list section.
7. exclude_regions - This allows you to exclude certain genomic regions from your analysis - just supply a bed formatted file for the regions to exclude. E.g. to exclude MHC

`chr6 25000000 35000000 MHC 0`

### Setting up tests

Final step is define what to test against what. 

    [TEST mytest1]
    ## this parameter must match a set of genes or regions defined in region_set_file 
    test_set=test1
    ## this parameter must match a set of genes or regions defined in region_set_file 
    control_set=control1

You can have as many of these sections as you would like but the test_set and control_set variables must be defined in your region set file.