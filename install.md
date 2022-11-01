# Installation


## Preparation
- install mamba (a fast reimplement of conda)
```sh
conda install mamba -n base -c conda-forge
```

- Python environment
```sh
mamba env create -f scrna-recom_centos.yaml -n scrna-recom
```

- R environment
```sh
# install R packages to scrna-recom environment
mamba activate scrna-recom
make conda-r
make r-pkgs
```

## scrnaRecom
```sh
remotes::install_github("WXlab-NJMU/scrna-recom", subdir="scrna-recom")
```

## pyscrnarecom
```sh
pip install -e scrna-recom
```