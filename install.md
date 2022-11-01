# Installation


## Preparation
- install mamba (a fast reimplement of conda)
```sh
conda install mamba -n base -c conda-forge
```

- Python environment
```sh
# linux
mamba env create -f scrna-recom_linux.yaml -n scrna-recom
# macOS
mamba env create -f scrna-recom_macos.yaml -n scrna-recom
```

- R environment
```sh
# install R packages to scrna-recom environment
mamba activate scrna-recom
make r-pkgs
```

## scrnaRecom
```sh
# install
remotes::install_github("WXlab-NJMU/scrna-recom", subdir="scrna-recom")
# uninstall
remove.packages("scrnaRecom")
```
> Excutable commands are available under the `scrnaRecom/exec` folder after installation. That could be one of the followings:
> - $HOME/miniconda3/envs/scrna-recom/lib/R/library/scrnaRecom/exec (install under scrna-recom environment)
> - $HOME/R/x86_64-pc-linux-gnu-library/4.0 (local installation in Linux)
>
> Please add that to `PATH`

## pyscrnarecom
```sh
# install
git clone git@github.com:WXlab-NJMU/scrna-recom.git
cd scrna-recom && python setup.py install
# uninstall
pip uninstall pyscrnarecom
```
> Excutable commands are available under the current environment.