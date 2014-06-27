### Creating recombination blocks using HapMap data

First download recombination data

`mkdir 2011-01_phaseII_B37_recombination;`
`curl -s
http://hapmap.ncbi.nlm.nih.gov/downloads/recombination/2011-01_phaseII_B37/genetic_map_HapMapII_GRCh37.tar.gz | tar -xvz`

Next open ./support/R/generate_hapmap_recomb_regions.R alter the recomb.dir parameter to the location of the downloaded recombination data (./2011-01_phaseII_B37_recombination). Alter the out.dir to point to a suitable location and save the file.

Run script:

`Rscript --vanilla ./support/R/generate_hapmap_recomb_regions.R`

### Downloading and index 1000 genome files

First download genotype data for population you are interested in, we use EUR population.

`curl -s ftp://share.sph.umich.edu/1000genomes/fullProject/2012.03.14/phase1_release_v3.20101123.snps_indels_svs.genotypes.refpanel.EUR.vcf.gz.tgz`

`mkdir by.chr`

`tar -C by.chr  -xvzf phase1_release_v3.20101123.snps_indels_svs.genotypes.refpanel.EUR.vcf.gz.tgz`

Sometimes these are not sorted correctly and tabix will moan. It's relatively simple to sort the files based on position.

`zcat file | head -1000 | grep -e '^##' > file.sort; zcat file | grep -ve '^##' | sort | -k2n > file.sort`

Of course the above command can be looped but that is left as an exercise for the reader.

Tabix works with bgzipped files therefore we need to convert and then we can create a tabix index.
`for i in `\ls *.gz`;do echo "Processing $i"; zcat $i | bgzip -c > $(basename $i .gz).bgz;echo "TABIXing $i"; tabix -p vcf $(basename $i .gz).bgz; done`


Hopefully now we have a directory of tabixed index vcf files. Next step is to use these to compute LD genomewide based on the recombination regions we have created.

### Computing LD

Open ./support/cal_r2_1kg_vcf.pl in a text editor and alter configuration settings. It's advisable to set the test flag to 1 when running initially to aid with debugging (see $logdir parameter also).

`perl cal_r2_1kg_vcf.pl > cal_r2_1kg_vcf.out 2>&1 &`

After this has run we next need to extract the r2 matrices from the R objects created. To do this open ./support/split_r2_1kg_vcf.pl in a text editor and alter the configuration settings.

`perl split_r2_1kg_vcf.pl > split_r2_1kg_vcf.out 2>&1 &`

### Creating index

We next create an index file that allows fast access to a particular LD matrix file based on physical overlap.

create_hapmap_index.R