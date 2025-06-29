In the GEO database, data with the term "array" in the experiment type refers to gene chip (or DNA microarray) data. This technology involves fixing a large number of known probes onto a chip surface, hybridizing labeled (fluorescent/chemiluminescent) sample DNA/RNA with the probes on the chip, and reflecting the abundance of target molecules through signal intensity. A probe is essentially a short nucleic acid fragment that can specifically bind to the target sequence through complementary pairing.

Below, I will use a non-small cell lung cancer dataset [GSE8894](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE8894) to illustrate how to convert probe IDs to gene IDs.

**Step 1: Download the Series Matrix File**

Open the [dataset details page](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE8894), scroll to the bottom under `Download family`, find `Series Matrix File(s)`, click it, and download the file named `xxx_series_matrix.txt.gz`.

![](https://raw.githubusercontent.com/oakesli/static/refs/heads/main/projects/okgeo/probe-to-gene/series-detail.png)
![](https://raw.githubusercontent.com/oakesli/static/refs/heads/main/projects/okgeo/probe-to-gene/download-series-matrix-file.png)

**Step 2: Extract the Series Matrix File**

After downloading and extracting `GSE8894_series_matrix.txt.gz`, we find that the `Series Matrix File` is not the gene expression profile file. The row names are not gene IDs but probe IDs. How can we convert probe IDs to gene IDs?

![](https://raw.githubusercontent.com/oakesli/static/refs/heads/main/projects/okgeo/probe-to-gene/probe-file.png)

As mentioned earlier, a probe uniquely corresponds to a gene. Using this mapping relationship, we can convert probe IDs to gene IDs. Typically, this mapping is stored in the platform annotation file.

**Step 3: Download the Platform Annotation Information**

(1) Method 1: Download from GEO

On the [dataset details page](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE8894), under the platform section, we can see the platform used for this dataset (i.e., the type of gene chip). Clicking this link takes us to the [platform details page](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GPL570).

![](https://raw.githubusercontent.com/oakesli/static/refs/heads/main/projects/okgeo/probe-to-gene/series-detail-platform.png)

On the platform details page, there is a `Data table` entry. The first column of this table is usually the probe ID. If we can find a column like `Gene Symbol` in this table, we can obtain the mapping between probe IDs and gene IDs. Click `Download full table` to download it.

![](https://raw.githubusercontent.com/oakesli/static/refs/heads/main/projects/okgeo/probe-to-gene/platform-detail.png)

However, not all platforms provide annotation tables on GEO. Even if they do, we might not find a column like `Gene Symbol`. What then? Another approach is to download the annotation file from the chip manufacturer's website.

(2) Method 2: Download from the Manufacturer's Website

GEO provides details about the manufacturer. Using a search engine, we can find the manufacturer's platform details page, where the annotation file is usually available. For example, for `GPL570`, we can search for its name,` Affymetrix Human Genome U133 Plus 2.0 Array`.

![](https://raw.githubusercontent.com/oakesli/static/refs/heads/main/projects/okgeo/probe-to-gene/manufacturer-platform-detail.png)
![](https://raw.githubusercontent.com/oakesli/static/refs/heads/main/projects/okgeo/probe-to-gene/manufacturer-annotation-file.png)

**Step 4: Convert Probe IDs to Gene IDs**

As mentioned earlier, one probe ID corresponds to one gene ID. However, one gene ID does not necessarily correspond to only one probe ID—there may be multiple probe IDs for a single gene ID. How should this be handled?

Depending on the research purpose, different methods can be used. For example, the mean or median of these probes can be taken as the gene expression value, or the maximum or minimum probe value can be used.

Here, I introduce a tool I developed called OkGEO. It is a graphical interface software that can convert probe IDs to gene IDs with just a few clicks.

The software is very easy to use:

(1) Select a probe file, in this case, `GSE8894_series_matrix.txt`;

(2) Select an annotation file, in this case, `GPL570-55999.txt`;

(3) Choose which column in the annotation file contains the gene ID, in this case, `Column 11`;

(4) Select the aggregation method when multiple probe IDs correspond to one gene ID, in this case, `Mean`;

(5) Choose an output file;

(6) Click `Convert` to instantly transform probe IDs into gene IDs.

![](https://github.com/oakesli/static/blob/main/projects/okgeo/probe-to-gene/probe-to-gene.png)
![](https://raw.githubusercontent.com/oakesli/static/refs/heads/main/projects/okgeo/probe-to-gene/gene-expression-profile-file.png)