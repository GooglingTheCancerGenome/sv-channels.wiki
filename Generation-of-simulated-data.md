```
wget ftp://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/reference/phase2_reference_assembly_sequence/hs37d5.fa.gz
d10eebe06c0dbbcb04253e3294d63efc  hs37d5.fa.gz
```
selecting chromosomes 10 and 12:
```
echo -e '10\n12' > seq.list
seqtk subseq hs37d5.fa.gz seq.list > 10_12_hs37d5.fa
md5sum 10_12_hs37d5.fa
b80f2327fc52323bf4e0986524edfd79  10_12_hs37d5.fa
```