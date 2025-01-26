# Tutorial on superenhancer prediction
dbscATAC had predicted a total of 213,835 SEs across 106, 125, and 289 tissue/cell types in human, mouse, and fly, respectively.
# Download the raw data 
Take GSE111586 for example, its raw data can be download from https://krishna.gs.washington.edu/content/members/mouse_ATAC_atlas_website/bams/
Can run to get all bam files:<br />
```perl
perl SE_download_rawdata.pl
```
# Preprocess from bam to fragment
Many tissues may have more than one bam files. For each tissue project, we should integrate multiple bam files into one and then transform it into one fragment file
Can run:<br />
```perl
perl SE_bamMerge_to_Fragment.pl
```
# Generation of cell type specific fragments
Onece the whole fragment file was generated from the scATAC-seq raw data and can be split into cell type specific partitions to call SEs:
```R
Rscript SE_Fragment_split.R
```




