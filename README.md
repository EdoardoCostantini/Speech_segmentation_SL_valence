# Speech Segmentation SL Valence

An online notebook with the analyses, tables, and plots, can be found [here](https://fpupillo.github.io/Speech_segmentation_SL_valence/)

## Repository structure

- `analysis.qmd`: Notebookd with the analyses of the statistical learning data. 
- figures/ Folders containing the plots produced by the scripts.
- group_data/ It contains the aggregated files.  
- R/ Subfolder with R script for data cleaning and preprocessing
- raw_data/ It contains the original files produced by Pavlovia. 
- raw_data_2/ It contains a copy of the rwa data, cleaned according to the `0.data_cleaning.R` script. 

## User manual

To reproduce the analysis in this repository follow these steps:

### 1. Install dependencies

1. Open an R sessions in the root folder of this repository.
2. Install the `renv` package by running the following command in an R console:

    ```R
    install.packages("renv")
    ```

3. Install the dependencies needed by this repository. 

    ```R
    renv::restore()
    ```

The dependencies will be installed exclusively for this project only in the renv/ folder.

### 2. Run the code

Render "analysis.qmd" script by running the following code in the R console:

```R
quarto::quarto_render("analysis.qmd")
```

or in a bash terminal:

```bash
quarto render analysis.qmd
```