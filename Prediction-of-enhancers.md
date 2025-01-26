# Tutorial on single-cell enhancer prediction
dbscATAC had identified 13,470,526 enhancers and 10,402,346 enhancer-gene interactions derived from 1,668,076 single cells spanning 1,028 tissue/cell types in 13 species.
# Download the raw data
Take GSE149683 for instance, its raw data can be download from https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE149683
Can run to get the Seurat rds files for all tissue samples:<br />
```perl
perl Enh_download_rawdata.pl
```
# Preprocess from the large matrix to cell tpye specific matrices
Based on the tissue/cell type annotations assigned to all cells, the large matrix extracted from the RDS file was divided into tissue/cell type specific sub-populations.
Can run:<br />
```R
Rscript Enh_RDS_split_into_celltype_matrix.R
```

# Calling for putative single-cell enhancers
To identify single-cell typical enhancers from hundreds of tissue/cell-type specific single cells, we improved a previously designed unsupervised method by introducing a weighting system to assign quality scores to each single cell and combining all cells' peak profiles to identify typical enhancers. <br />
In this approach, the ATAC peak profile of each single cell was treated as an independent dataset. Our method operates under the assumption that higher-quality datasets are more strongly associated with predicted enhancers, while lower-quality datasets have weaker associations. By comparing the similarities among all single-cell datasets, a relative quality score was assigned to each dataset. Traditionally, the scATAC-seq matrix is binarized to reflect the ‘open’ or ‘closed’ state of chromatin, based on the sparsity of the data and the conceptual framework of chromatin accessibility. However, a recent study demonstrated that modeling fragment counts, rather than binarizing the matrix, preserves quantitative regulatory information and improves the analysis of scATAC-seq data.<br /> 
To better evaluate the similarity between the datasets of any two single cells (e.g.and), we employed the Tanimoto Coefficient to calculate their correlation. The improved unsupervised learning approach is integrated with the Cicero tool to accurately identify single-cell enhancers and their target genes.<br />
 can run:
```R and perl
Rscript Enh_RDS_split_into_celltype_matrix.R
perl Enh_Calling_for_putative_enhancers.pl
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












