The sequence data in this project are organised into multiple distinct sources.  
Each source contains data in either GenBank XML or plain FASTA format.  
The type of data is indicated by the name of the source (all GenBank XML sources contain 'ncbi' in the name).

GenBank XML files are imported into this project directly from [**NCBI GenBank**](https://www.ncbi.nlm.nih.gov/genbank/) using [an appropriately configured](https://github.com/giffordlabcvr/Flavivirus-GLUE/blob/master/modules/core/flaviviridaeNcbiReferenceImporter.xml) version of GLUE's **GenBank importer module**.  
The core Flavivirid-GLUE project contains a single NCBI-derived source - [**ncbi-refseqs**](https://github.com/giffordlabcvr/Flavivirus-GLUE/tree/master/sources/ncbi-refseqs) - that contains 'master reference' genome sequences for each flavivirid species included in this project.

Where possible, we prefer to use sequences obtained via GenBank since it represents the principle source of published nucleotide sequence data.  
However, FASTA sources can also be used in GLUE, making it straightforward to expand private instances of this GLUE project with unpublished sequences.

Genbank sequences are uniquely identified within GLUE projects by their GenBank accession numbers.  
Sequences included in this project are linked to [**auxiliary data in tabular format**](https://github.com/giffordlabcvr/Flavivirus-GLUE/blob/master/tabular/core/flavi-ncbi-refseqs-side-data.tsv).

Flavivirid sequence-associated data recorded in Flavivirid-GLUE are as follows:

| Parameter           | Type     | Definition                                         |
|---------------------|----------|----------------------------------------------------|
| *full_name*         | VARCHAR  | Full name of the virus this sequence is derived from |
| *name*              | VARCHAR  | Abbreviated name of the virus this sequence is derived from |
| *subfamily*         | VARCHAR  | Taxonomy - virus subfamily (proposed)               |
| *supergenus*        | VARCHAR  | Taxonomy - virus supergenus (proposed)              |
| *genus*             | VARCHAR  | Taxonomy - virus genus                             |
| *subgenus*          | VARCHAR  | Taxonomy - virus subgenus                          |
| *clade*             | VARCHAR  | Taxonomy - virus clade                             |
| *segment*           | INTEGER  | Genome segment (Jingmenviruses only)               |
| *host_group*        | VARCHAR  | Taxonomic group of host species                    |
| *vector_group*      | VARCHAR  | Taxonomic group of vector species                  |
| *reservoir_group*   | VARCHAR  | Taxonomic group of reservoir species               |
| *isolate_name*      | VARCHAR  | Name of the virus isolate this sequence is derived from |
| *isolation_host*    | VARCHAR  | Species (Latin binomial) virus was isolated from   |
| *length*            | INTEGER  | Length of the sequence                             |
| *pubmed_id*         | INTEGER  | PubMed ID of manuscript associated with sequence   |
| *gb_create_date*    | GenBank  | GenBank creation date of the sequence              |
| *gb_update_date*    | VARCHAR  | Date of most recent GenBank update                 |
| *country*           | VARCHAR  | Country where virus was isolated                   |
| *place_sampled*     | VARCHAR  | Location of sampling (state, region, or city)      |
| *collection_year*   | INTEGER  | Year virus was isolated                            |
| *collection_month*  | VARCHAR  | Month virus was isolated                           |
| *collection_month_day* | VARCHAR | Day of month virus was isolated                   |

These data are recorded in GLUE's underlying relational database.  
GLUE's [**core database schema**](http://glue-tools.cvr.gla.ac.uk/#/coreSchema) was extended to include these fields, as defined in this [**schema extensions file**](https://github.com/giffordlabcvr/Flavivirus-GLUE/blob/master/glue/build/core/flaviviridaeSchemaExtensions.glue).
