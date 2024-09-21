The sequence data in this project are organised into multiple distinct sources.

Each source contains data in either GenBank XML or plain FASTA format.

The type of data is indicated by the name of the source (all GenBank XML sources contain 'ncbi' in the name).

GenBank XML files are imported into this project directly from [**NCBI GenBank**](https://www.ncbi.nlm.nih.gov/genbank/) using [an appropriately configured](https://github.com/giffordlabcvr/Flavivirus-GLUE/blob/master/modules/core/flaviviridaeNcbiReferenceImporter.xml) version of GLUE's **GenBank importer module**.

The core Flavivirid-GLUE project contains a single NCBI-derived source - [**ncbi-refseqs**](https://github.com/giffordlabcvr/Flavivirus-GLUE/tree/master/sources/ncbi-refseqs) - that contains 'master reference' genome sequences for each flavivirid species included in this project.

Where possible, we prefer to use sequences obtained via GenBank since it represents the principle source of published nucleotide sequence data.

However, FASTA sources can also be used in GLUE, making it straightforward to expand private instances of this GLUE project with unpublished sequences.

Genbank sequences are uniquely identified within GLUE projects by their GenBank accession numbers.  
Sequences included in this project are linked to [**auxiliary data in tabular format**](https://github.com/giffordlabcvr/Flavivirus-GLUE/blob/master/tabular/core/flavi-ncbi-refseqs-side-data.tsv).

