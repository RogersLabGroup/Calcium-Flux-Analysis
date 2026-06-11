# Calcium-Flux-Analysis

Short python script to visually compare the results from calcium flux analysis.

## Get started

This repository holds a jupyter notebook used for processing and visual analysis of calcium flux data.

- Have conda or another environment manager for python installed. You will also need someway to view and run a jupyter notebook.
- Install the following packages
  - python=3.12
  - numpy
  - pandas
  - seaborn
  - jupyterlab
  - ipython
  - openpyxl
- Prepare excel file
  - this script expects the headers to differentiate between conditions and replicates
  - the condition name and replicate name are separated by a dash
    - example: SGC_Control_1-1
    - This would be the condition "SGC_Control_1" and replicate "1"
  - We also provide an excel file as an example
- Run the notebook cell by cell starting from the top.
- Some steps may take a while to run as 95% confidence intervals are calculated via a bootstrapping method for many points of data over time
