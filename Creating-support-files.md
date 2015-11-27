###  Introduction

Some of VSEAMS efficiency is derived from the fact that it's not too onerous with modern GRID computing to 
compute and store LD for blocks of the genome. In the future, and subject to interest it might be possible to make this resource available for download. For the time being however, we provide some scripts that will allow interested users to compute these files for their reference files for interest. 

Note these files are required for VSEAMS to run but this is a one off setup task and once complete the files are relevant to all subsequent analysis.

### First, create a directory where all your VSEAMS files will go
We will make this directly below $HOME, but you may well want to put this somewhere where you have more storage.
```
cd
mkdir vseams
cd vseams
git clone https://github.com/ollyburren/vseams.git
mkdir output # this is where out.dir will point
```

### <a name="#hapmap_re"></a> Creating recombination blocks using HapMap data

First download recombination data

```
mkdir 2011-01_phaseII_B37_recombination;
curl -s \
http://hapmap.ncbi.nlm.nih.gov/downloads/recombination/2011-01_phaseII_B37/genetic_map_HapMapII_GRCh37.tar.gz\
| tar -xvz
```

Next open vseams/support/R/generate_hapmap_recomb_regions.R alter the recomb.dir parameter to the location of the downloaded recombination data (if you followed the suggestions above, this will be $HOME/vseams/2011-01_phaseII_B37_recombination - to check the value of $HOME, do 
```
echo $HOME
```
at a shell prompt, and replace $HOME by this string, for recomb.dir and out.dir below). 

Alter the out.dir to point to a suitable location where you want the output to be put (if you followed the suggestions above, this will be $HOME/vseams/output).

Finally, save the file.

Run script:

```
R CMD BATCH --vanilla vseams/support/R/generate_hapmap_recomb_regions.R
```

### Downloading and indexing 1000 genome files

## Prerequisites
If you have all of the Perl and R libraries installed see [here](https://github.com/ollyburren/vseams/wiki/Dependencies) you should have all that is necessary for the following steps. You will however need tabix see [here](http://samtools.sourceforge.net/) for further details.

First download genotype data for population you are interested in, we use EUR population.

```
curl -s ftp://share.sph.umich.edu/1000genomes/fullProject/2012.03.14/phase1_release_v3.20101123.snps_indels_svs.genotypes.refpanel.EUR.vcf.gz.tgz | tar -xvzf -
```

Sometimes these are not sorted correctly and tabix will moan. It's relatively simple to sort the files based on position.

```
TABIX_BIN_DIR=PATH TO YOUR TABIX DIR
export TABIX_BIN_DIR
for i in `\ls *.gz`;do
echo "Sorting $i"
outfile=$(basename $i gz)sorted;
zcat $i | head -1000 | grep -e '^##' > $outfile; zcat $i | grep -ve '^##' | sort -k2n > $outfile
echo "BGZIP $outfile"
bgzfile=$(basename $i .gz).bgz
$TABIX_BIN_DIR/bgzip -c $outfile > $bgzfile
\rm $outfile
echo "Indexing $bgzfile"
$TABIX_BIN_DIR/tabix -p vcf $(basename $i .gz).bgz
echo "$outfile";
done
```

Hopefully now we have a directory of tabixed index vcf files. Next step is to use these to compute LD genomewide based on the recombination regions we have created.

### Setting up _macd_

VSEAMS uses [macd]( http://github.com/ollyburren/macd/). See the [wiki](https://github.com/ollyburren/macd/wiki) for further details on setting this component up. 

### Computing LD

Open vseams/support/perl/cal_r2_1kg_vcf.pl in a text editor and alter configuration settings. It's advisable to set the test flag to 1 when running initially to aid with debugging.  If you have followed the locations above, then you should set
```
use lib '$HOME/vseams/macd/lib';
## this is the ini file created when macd was installed
my $grid_cnf = 'FILL ME IN';
my $log_dir = '$HOME/vseams/log';
```
where `$HOME` is expanded as above.
Also fill in these variables with dir created in section [[Creating recombination blocks using HapMap data|#hapmap_re]] above.
```
# location of recombination frequency based LD blocks from previous step
my $DATADIR = 'FILL ME IN';
my $OUTDIR = 'FILL ME IN';
```
Then run:
perl vseams/support/perl/cal_r2_1kg_vcf.pl > cal_r2_1kg_vcf.out 2>&1 &
```

After this has run we next need to extract the r2 matrices from the R objects created. To do this open ./support/split_r2_1kg_vcf.pl in a text editor and alter the configuration settings.

```
perl split_r2_1kg_vcf.pl > split_r2_1kg_vcf.out 2>&1 &
```

### Creating index

We next create an index file that allows fast access to a particular LD matrix file based on physical overlap.
Open ./support/create_hapmap_index.R in a text editor and update in.dir parameter to point to the output directory of the split_r2_1kg_vcf.pl command, out.file is the source file for the object created (note that it is an R object so give it a suitable extension).

Finally run 

```
R CMD BATCH --vanilla ./support/R/create_hapmap_index.R
```