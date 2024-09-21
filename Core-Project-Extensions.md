Flavivirus-GLUE extends GLUE's [core schema](http://glue-tools.cvr.gla.ac.uk/#/coreSchema) by incorporating additional fields in the sequence table and a project-specific custom table called 'isolate'. The isolate table links to the main 'sequence' table and contains information about viral isolates, including species, date, and location of sampling.

Schema extensions are defined [here](https://github.com/giffordlabcvr/Flavivirus-GLUE/blob/master/glue/build/core/flaviviridaeSchemaExtensions.glue).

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


