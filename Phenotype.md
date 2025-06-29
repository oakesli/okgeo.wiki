Below, I will use a non-small cell lung cancer dataset [GSE8894](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE8894) to demonstrate how to extract phenotypic information from GEO data.

On the GEO website, phenotypic information is typically found in the `Characteristics` section of each sample's details page. For example, take [GSM225465](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM225465):

![](https://raw.githubusercontent.com/oakesli/static/refs/heads/main/projects/okgeo/phenotype/sample-detail.png)

Generally, opening a sample details page is only necessary to check which fields are available in the phenotypic information. GEO usually provides phenotypic data for all samples in the `Series Matrix File`, where lines starting with `!Sample_` contain the sample phenotype information:

![](https://raw.githubusercontent.com/oakesli/static/refs/heads/main/projects/okgeo/phenotype/series-detail.png)
![](https://raw.githubusercontent.com/oakesli/static/refs/heads/main/projects/okgeo/phenotype/series-matrix-file.png)

Using the `Phenotype` feature in `OkGEO`, you can extract this phenotypic information from the `Series Matrix File` with just one click. The software is very simple to use:

(1) Select a `Series Matrix File`. In this case, `GSE8894_series_matrix.txt`.

(2) Choose an output phenotype file path.  Here, `phenotype.txt`.

(3) Click "Parse" to automatically extract the phenotypic information.

![](https://raw.githubusercontent.com/oakesli/static/refs/heads/main/projects/okgeo/phenotype/phenotype.png)
![](https://raw.githubusercontent.com/oakesli/static/refs/heads/main/projects/okgeo/phenotype/phenotype-file.png)