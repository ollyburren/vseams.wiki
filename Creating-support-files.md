### Creating recombination blocks using HapMap data

First download recombination data

`mkdir 2011-01_phaseII_B37_recombination;`
`curl -s
http://hapmap.ncbi.nlm.nih.gov/downloads/recombination/2011-01_phaseII_B37/genetic_map_HapMapII_GRCh37.tar.gz | tar -xvz`

Next open ./support/R/generate_hapmap_recomb_regions.R alter the recomb.dir parameter to the location the downloaded recombination data (./2011-01_phaseII_B37_recombination). Alter the out.dir to point to a suitable location and save the file.

`Rscript --vanilla ./support/R/generate_hapmap_recomb_regions.R`

### Creating LD matrices using 1kgenomes data.

First download genotype data for population you are interested in, we use EUR population.

`curl -s ftp://share.sph.umich.edu/1000genomes/fullProject/2012.03.14/phase1_release_v3.20101123.snps_indels_svs.genotypes.refpanel.EUR.vcf.gz.tgz`

`mkdir by.chr`

`tar -C by.chr  -xvzf phase1_release_v3.20101123.snps_indels_svs.genotypes.refpanel.EUR.vcf.gz.tgz`

Sometimes these are not sorted correctly and tabix will moan. It's relatively simple to sort the files based on position.

`zcat file | head -1000 | grep -e '^##' > file.sort; zcat file | grep -ve '^##' | sort | -k2n > file.sort`

Of course the above command can be looped but that is left as an exercise for the reader.

Tabix works with bgzipped files therefore we need to convert and then we can create a tabix index.

`zcat file | bgzip -c > file.bgz; tabix -p vcf -f file.bgz`

Hopefully now we have a directory of tabixed index vcf files. Next step is to use these to compute LD genomewide based on the recombination regions we have created. However, there is an intermediate step first of converting VCF format to snpMatrix format so we can compute these in R using the snpStats package.

 

