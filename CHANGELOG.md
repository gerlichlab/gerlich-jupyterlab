# Changelog

Images are in `/groups/gerlich/labinfo/Methods/singularity_images/`, named
`gerlich-jupyterlab-<date>.sif`. The exact package versions of the newest image are in
`jupyterlab-lock.txt` and `gerlich-lock.txt`.

## 2026-12-02-2

- Fixed: the 2026-12-02 image still moved deleted files to the trash, so deleting under
  `/groups` still failed. Now deleting removes the file for good, as described below.

## 2026-12-02

- Deleting a file in JupyterLab now removes it for good. Before, deleting files under
  `/groups` failed, because JupyterLab couldn't create a trash folder there. To get a
  file back, copy it from the hidden `.snapshot` folder.
- Added jupytext: open `.py` files as notebooks, pair notebooks with `.py` files, and
  run `jupytext --execute` from the command line.

## 2026-11-26

The first image for CBE.next. It replaces
[gerlich_jupyter](https://github.com/gerlichlab/gerlich_jupyter), whose last version
(1.9) ran on the old CBE.

What changed compared with gerlich_jupyter 1.9:

- **Starting it:** an OpenOnDemand app instead of JupyterHub (see the README).
- **Building it:** Apptainer definition files instead of a Dockerfile and Jenkins.
  Packages come from conda-forge and bioconda only, no more `defaults`.
- **Python 3.12** (was 3.9) and **JupyterLab 4.6** (was 3.x).
- **The lab packages have their own kernel**, "Python (gerlich)". Your own conda
  environments can be added as kernels too.
- **New:** Jupyter AI with Claude, working interactive widgets (anywidget, ipympl),
  and Claude Code in terminals.
- **numpy stays at 1.26.** cooltools 0.7.1, the newest version, doesn't work with
  numpy 2 yet. We'll move to numpy 2 once a new cooltools supports it.

Packages added to the lab environment: cooltools, bioframe, pybbi, pybigtools, panel,
holoviews, bokeh, matplotlib-venn, colormaps, openpyxl, scikit-posthocs, igraph,
natsort, more-itertools.

Packages from 1.9 that are no longer included: pybedtools and pybigwig (use pybbi or
pybigtools), chromosight, lmfit, shap, opencv, pyensembl, fastparquet, graphviz,
cython, pytest, dask-labextension, OnTAD and cooler_ontad, and linescan. If you need
one of them, install it in your own environment, or ask for it to be added.
