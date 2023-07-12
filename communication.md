# Cell-to-Cell Communication
> Tools: CellChat
>


## Usages

```sh
 Rscript cell-communication.R <input> <outdir> <project> [options]

scRNA-seq Cell Communication Analysis using CellChat

positional arguments:
  infile         input SeuratObject rds
  outdir         output result folder
  project        project name

flags:
  -h, --help     show this help message and exit

optional arguments:
  -x, --opts     RDS file containing argument values
  -m, --method   current support is CellChat [default: CellChat]
  -s, --species  human or mouse [default: human]
  -c, --cores    cores to do parallel [default: 20]
```

## Examples

```sh
 # SingleR
 Rscript cell-communication.R examples/two-samples.rds ~/tests/communication test
```

### Outputs
```sh
communication
├── test.celltype.SingleR.dataset=MonacoImmuneData.barcodes.detail.tsv       # barcode annotation statistics
├── test.celltype.SingleR.dataset=MonacoImmuneData.clusters.detail.tsv       # cluster annotation statistics
├── test.celltype.SingleR.dataset=MonacoImmuneData.pdf                       # annotation figures
├── test.celltype.SingleR.dataset=MonacoImmuneData.rds                       # annotation results
```

<img alt="cluster annotationl" src="https://github.com/WXlab-NJMU/scrna-recom/blob/main/img/anno-1.png" width="40%" height="20%">
<img alt="barcode annotation" src="https://github.com/WXlab-NJMU/scrna-recom/blob/main/img/anno-2.png" width="40%" height="20%">
