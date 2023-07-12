# Cell-to-Cell Communication
> Tools: CellChat
>


## Usages

```sh
 Rscript cell-communication.R <input> <outdir> <project> [options]

scRNA-seq Cell Communication Analysis using CellChat

positional arguments:
  infile         input SeuratObject rds, Idents should be set to celltype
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
├── test.interaction.cellchat.init.rds
├── test.interaction.cellchat.infer.rds
├── test.interaction.cellchat.inferred_network_ligands.tsv
├── test.interaction.cellchat.inferred_network_pathway.tsv
└── test.interaction.cellchat.output.pdf
```
<img width="876" alt="image" src="https://github.com/WXlab-NJMU/scrna-recom/assets/17737347/4b63ae36-51a9-423b-b764-92663231074a">
<img width="693" alt="image" src="https://github.com/WXlab-NJMU/scrna-recom/assets/17737347/8e805889-a471-4e22-a436-1b570ce9b4f6">
<img width="821" alt="image" src="https://github.com/WXlab-NJMU/scrna-recom/assets/17737347/b90c5607-0fda-4455-9005-ed571e606ca4">
