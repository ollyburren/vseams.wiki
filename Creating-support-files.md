### Creating recombination blocks using HapMap data

First download recombination data

`mkdir 2011-01_phaseII_B37_recombination;`
`curl -s
http://hapmap.ncbi.nlm.nih.gov/downloads/recombination/2011-01_phaseII_B37/genetic_map_HapMapII_GRCh37.tar.gz | tar -xvz`

Next open ./support/R/generate_hapmap_recomb_regions.R alter the recomb.dir parameter to the location the downloaded recombination data (./2011-01_phaseII_B37_recombination). Alter the out.dir to point to a suitable location and save the file.

`Rscript --vanilla ./support/R/generate_hapmap_recomb_regions.R`

### Creating LD matrices using 1kgenomes data.