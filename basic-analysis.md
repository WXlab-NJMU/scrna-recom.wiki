# Basic analysis
>Tools: scanpy

# Usage
```sh
Run Scanpy Standard Analysis

positional arguments:
  indir                 cellranger filtered_feature_bc_matrix directory
  outdir                output directory

options:
  -h, --help            show this help message and exit
  --minGenes MINGENES   min gene counts for one cell
  --maxGenes MAXGENES   max gene counts for one cell
  --minCells MINCELLS   min cell counts for one gene
  --maxMT MAXMT         max percentage of mitochondrial
  --markerTesting MARKERTESTING
                        testing method used to find marker genes
  --focusedGenes [FOCUSEDGENES ...]
                        gene list, separated by space
  --pcNums PCNUMS       run clustering and umap with the fixed pc counts
  --neighbors NEIGHBORS
                        neighbors used to find cluster
```

## Outputs
```sh
```