Genome-Length Reference Sequences
---------------------------------

The CHIKV extension layer includes a set of genome-length CHIKV reference sequences from NCBI Nucleotide, in a source called "ncbi-refseqs-eiav."

Details for each isolate and sequence can be found in the accompanying [data file](https://github.com/giffordlabcvr/CHIKV-GLUE/blob/main/tabular/extension/eiav/eiav-refseqs.tsv).

A reference phylogeny was generated using maximum likelihood phylogenetic reconstruction, implemented in RAXML. An annotated phylogeny **[PDF](https://github.com/giffordlabcvr/CHIKV-GLUE/blob/main/trees/internal/eiavReferencePhylogenyMidpointRerooted.tree.pdf)** is provided in this repository.

The reference phylogeny defines the following genotypes and subtypes:

-   **Genotype American**: 
-   **Genotype Asian**: 
-   **Genotype European**

* * * * *

Sequence Metadata
-----------------

Additionally, this CHIKV extension layer includes comprehensive metadata linked to each CHIKV sequence. Metadata categories include:

-   Sequence information (length, publication date)
-   Taxonomic data (genotype, subtype)
-   Isolate data (host species, sampling date, location, isolation source)

* * * * *

Nuccore Sequences
-----------------

The CHIKV extension layer contains a regularly updated set of CHIKV sequences downloaded from NCBI Nucleotide (GenBank), under the source "ncbi-nuccore-eiav." This set excludes the genome-length references listed above.

These sequences are linked to standardized [metadata](#) extracted from GenBank XML using GLUE's `GenbankXmlPopulator` module. In cases where isolate data are missing from GenBank entries, we have supplemented these fields with values obtained through our CHIKV origins investigation. Missing data are added to the Lentivirus-GLUE database using GLUE's `textFilePopulator` module, configured in this [XML file](https://github.com/giffordlabcvr/CHIKV-GLUE/blob/main/modules/build/extension/eiav/sideDataImporterSrlv.xml).

Genotype and subtype assignments for all nuccore sequences, previously calculated using a maximum likelihood-based [genotyping tool](https://github.com/giffordlabcvr/Lentivirus-GLUE/wiki/CHIKV-Genotyping-Tools) provided with this extension, are also imported from a [tabular file](https://github.com/giffordlabcvr/CHIKV-GLUE/blob/main/tabular/extension/eiav/eiav-mlca-results.tsv).

* * * * *

Alignment Tree
--------------

This extension layer establishes a dedicated alignment tree, rooted on bovine viruses, complementing the genus-level alignment tree created during the Lentivirus-GLUE build.

The alignment tree defines three clade categories:

1.  **Genotype**: 

* * * * *