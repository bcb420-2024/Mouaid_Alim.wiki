This page goes over my answers and results for the G:Profiler homework assignment where we perform gene-set enrichment analysis on a given list of genes. The list of genes can be found here: [Gene List](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt). This enrichment analysis was conduct on [G:Profiler](https://biit.cs.ut.ee/gprofiler/gost). The data sources we looked at were Reactome, Go biologoical process, and Wiki pathways. We conducted Multiple hypothesis testing using Benjamini hochberg significance threshold. This [G:Profiler Tutorial](https://baderlab.github.io/CBW_Pathways_2023/gprofiler-lab.html#gprofiler-lab) helped me work through this homework and know where certain elements were in the page. Below are the questions answered about the enrichment analysis.

### 1. What is the top term returned in each data source?

* For the `Gene Ontology Biological Processes` data source the top term was named `immune system process` with `Term ID: GO:0002376`
* For the `Reactome` data source the top term returned was named `Immune System` with `Term ID: REAC:R-HSA-168256`. 
* For the `wikipathways` data sources, the top term returned was named `Allograft rejection` with `Term ID: WP:WP2328`

### 2. How many genes are in each of the above genesets returned?

* The gene set size for the `immune system process` gene set was `2776`.
* The gene set size for the `Immune System` gene set was `2052`
* The gene set size for the `Allograft rejection` gene set was `88`

### 3. How many genes from our query are found in the above genesets?

* There were 290 genes from our query in the `immune system process` gene set
* There were 222 genes from our query in the `Immune System` gene set
* There were 32 genes from our query in the `Allograft rejection` gene set

### 4. Limit the size of the returned genesets to be from 5 to 200. Any changes in the results?

* After introducing the limit on the size, there was a decrease in total number of gene sets in the results of the `Gene Ontology Biological Processes` data source from 1478 gene sets to 1004 gene sets. Additionally, the new top term returned for this data source was named `antigen processing and presentation` with `Term ID: GO:0019882`. This gene set had a size of 115 and there were 44 genes from our query in the gene set.
* After introducing the limit on the size, there was a decrease in total number of gene sets in the results of the `Reactome` data source from 131 total gene sets to 106 gene sets. Additionally, the new top term returned for this data source was named `Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell` with `Term ID: REAC:R-HSA-198933`. This gene set had a size of 181 and there were 47 genes from our query in the gene set.
* The only change to the results for the `wikiPathways` data sources was a decrease in total number of gene sets in the results from 60 to 58.

### 5. Which of the 4 ovarian cancer expression subtypes do you think the gene list represents?

* When it comes to ovarian cancer expression subtypes, the 4 subtypes are mesenchymal, immunoreactive, differentiated and proliferative.
* Given that the top results from the above data sources were gene sets like `immune system process`, `Immune System` and `Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell`, I would naturally reach the assumption that gene list represents the immunoreactive subtype
