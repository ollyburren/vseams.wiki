### Preparing GWAS summary stats

GWAS sumary statistic files should be in zero based [bed format](http://genome.ucsc.edu/FAQ/FAQformat.html#format1), although only the first 4 columns are of importance.
Here is an example

    chr1	175664944	175664945	rs1155911	0.358187454859008
    chr1	119496578	119496579	rs1155949	0.760970032399722
    chr1	217020294	217020295	rs1156007	0.681533724626149
    chr1	78851271	78851272	rs1156031	0.343285772983744
    chr1	92442694	92442695	rs1156281	0.347979470318561

### Preparing Gene list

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

