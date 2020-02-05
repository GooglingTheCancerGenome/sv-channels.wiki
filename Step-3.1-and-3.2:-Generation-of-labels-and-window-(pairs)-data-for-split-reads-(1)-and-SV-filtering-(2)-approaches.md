# SV labelling
Currently, the following two scripts can be used to generate labelled JSON files:
* split reads approach: [label_window_pairs_on_split_read_positions.py](https://github.com/GooglingTheCancerGenome/CNN/blob/dev/scripts/genome_wide/label_window_pairs_on_split_read_positions.py)
* SV filtering approach: [label_window_pairs_with_svcallset.py](https://github.com/GooglingTheCancerGenome/CNN/blob/dev/scripts/genome_wide/label_window_pairs_with_svcallset.py)

**label_window_pairs_on_split_read_positions.py**
Input arguments:
* ibam: input BAM file. Only used to get the dictionary {keys:chromosome names, values:chromosome lengths} with the function [get_chr_len_dict](https://github.com/GooglingTheCancerGenome/CNN/blob/d88ea3ec24a63a132587b561f2d34b8c2571f152/scripts/genome_wide/functions.py#L297). The same dictionary could be obtained from the FAI index.
* sample: sample ID, used to reconstruct the path to the folder containing the channel data. Used to find the directory with the channel data ("outputpath/sample")
* window: window size to consider (default: 200 bp). This must be the same window size used with [create_window_pairs.py](https://github.com/GooglingTheCancerGenome/CNN/blob/dev/scripts/model/data/create_window_pairs.py) to generate the window data.
* ground_truth: ground_truth SV callsets (deletions), one among:
    - GIAB sample [NA12878](https://www.nature.com/articles/sdata201625) (HG001): [Personalis_1000_Genomes_deduplicated_deletions.bed](https://zenodo.org/record/3526703). Dataset obtained with the svclassify method.
    - GIAB sample NA24385 (HG002): `HG002_SVs_Tier1_v0.6.PASS.vcf.gz`. Filtered (PASS) deletions from the [NIST_SVs_Integration_v0.6](ftp://ftp-trace.ncbi.nlm.nih.gov/giab/ftp/data/AshkenazimTrio/analysis/NIST_SVs_Integration_v0.6/HG002_SVs_Tier1_v0.6.vcf.gz) dataset. [on bioRxiv](https://www.biorxiv.org/content/10.1101/664623v3). NA24385 SVs were also characterized with [PacBio CCS reads](https://www.biorxiv.org/content/10.1101/519025v2).
    - [Synthetic diploid CHM1_CHM13](https://www.nature.com/articles/s41592-018-0054-7): mix of two haploid cell lines CHM1 and CHM13 sequenced with PacBio. Ground truth deletion callset published in [Huddleston2016](https://genome.cshlp.org/content/27/5/677.full). [SV callset](http://eichlerlab.gs.washington.edu/publications/Huddleston2016/structural_variants/CHM1_CHM13_pseudodiploid_SVs.vcf.gz).
   - in artificial data mode: SURVIVOR [SV file](https://github.com/fritzsedlazeck/SURVIVOR/wiki/Methods-and-Parameter) for deletions and insertions (INDEL), inversions (INV), tandem duplications (DUP) or inter-chromosomal translocations (TRA).
* outputpath: directory containing the channel data per sample
* out: output filename
* logfile: name of the logfile

**label_window_pairs_with_svcallset.py**
Most of the input arguments are the same as for `label_window_pairs.py` apart from:
* sv_caller: GRIDSS or manta SV callset in BEDPE format, generated using the [StructuralVariantAnnotation](https://bioconductor.org/packages/devel/bioc/vignettes/StructuralVariantAnnotation/inst/doc/vignettes.html) R/Bioconductor package

# Generation of window data
The script [create_window_pairs.py](https://github.com/GooglingTheCancerGenome/CNN/blob/dev/scripts/model/data/create_window_pairs.py) takes care of generating the training data from the labelled (pair of) positions.

Input arguments are:
* bam: BAM file, not used currently, it can be safely deleted.
* outputpath: folder where to place the output files (parent folder of the _chr_array_)
* sample: sample name
* logfile: name of the logfile
* window: window size. It must be the same as the window size used in generating the labels.
* sv_caller: if in 'SV filtering' mode, the name of the SV caller used in the labelling. In 'split reads' mode this parameter is equal to the empty string ('')
* mode: training/test. Used to either split the data in positive (DEL) and negative (noDEL) sets (training mode) or not splitting the data (test mode).
* save_npz: boolean. Output files by default are saved in carray format (for large arrays). By setting save_npz to True the data can be also saved in Numpy NPZ format.

Output: 
* One (test mode) or two (training mode) bcolz carray(s) with suffix '_win200_carray' (if window size is 200 bp) with label info in metadata
* If save_npz is set to True: one (test mode) or two (training mode) NPZ file(s) with label info