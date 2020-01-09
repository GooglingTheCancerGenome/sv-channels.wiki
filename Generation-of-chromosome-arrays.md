The script [chr_array](https://github.com/GooglingTheCancerGenome/CNN/blob/dev/scripts/genome_wide/chr_array.py) expects the following input:
* a bigWig file generated with the [GEM library](https://sourceforge.net/projects/gemlibrary/files/gem-library/) with the [SGE script](https://github.com/GooglingTheCancerGenome/CNN/blob/dev/scripts/mappability/SGE_scripts/run_gem.sh) containing the mappability track for 151 bp reads (see files GRCh37.151mer.bw and GRCh38.151mer.bw respectively for the two versions of the reference genome). The GEM library is currently not on conda. The conda package [Gem](https://anaconda.org/hcc/gem) is another program. <- *AK: so why not using this one in combination with `ucsc-bedgraphtobigwig` (bioconda)?*
* a split_reads.json.gz file generated with [split_reads](https://github.com/GooglingTheCancerGenome/CNN/blob/dev/scripts/genome_wide/split_reads.py)
* a clipped_reads.json.gz file generated with [clipped_reads](https://github.com/GooglingTheCancerGenome/CNN/blob/dev/scripts/genome_wide/clipped_reads.py)
* a [chromosome_name]_coverage.npy.gz file for each chromosome, generated with [coverage](https://github.com/GooglingTheCancerGenome/CNN/blob/dev/scripts/genome_wide/coverage.py)
* a [chromosome_name]_clipped_read_distance.json.gz file for each chromosome, generated with [clipped_read_distance](https://github.com/GooglingTheCancerGenome/CNN/blob/dev/scripts/genome_wide/clipped_read_distance.py)
* a [chromosome_name]_snv.npy.gz file for each chromosome, generated with [snv](https://github.com/GooglingTheCancerGenome/CNN/blob/dev/scripts/genome_wide/snv.py)

The script generates one [bcolz carray](https://bcolz.readthedocs.io/en/latest/tutorial.html) for each chromosome.

*AK: What's the structure of JSON?*
