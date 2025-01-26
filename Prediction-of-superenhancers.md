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
# Calling for putative single-cell super-enhancers
To use the ROSE algorithm to call super-enhancers, each cell type specific fragment should be transformed into bam file and then the gff file by the macs2, can run:
```perl
perl SE_Calling_for_putative_SEs.pl
```
The result can be viewed as:<br />
![30078704_celltype_Thymus_Regulatory_T_cells_Plot_points](https://github.com/user-attachments/assets/2632a28b-1e5b-438d-9717-91e0b6b8c923)

# Filterring by the single-cell enhancers
To obtain the final super-enhancers, the putative single-cell super-enhancers should be filtered by the single-cell enhancers. Only the super-enhancers overlapping with single-cell enhancers are retained:
```perl
perl SE_filterring_by_enhancers.pl
```
#Visualization of single-cell super-enhancers vs. typical enhancers
Can run::<br />
```perl
perl SE_visualization_by_deeptools.pl
```
Get the Visualization:<br />
![example](https://github.com/user-attachments/assets/a9c1d4b7-4549-4c5b-99d1-31886b1702f7)












