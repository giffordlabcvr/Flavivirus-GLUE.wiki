EFV sequences were recovered from whole genome sequence (WGS) assemblies via **database-integrated genome screening (DIGS)** using the [**DIGS tool**](https://giffordlabcvr.github.io/DIGS-tool/).

![Species with endogenous flaviviruses](./images/eve-header2.png)

> **Species With EFVs** Some of the species in which we identified novel **endogenous flaviviral elements (EFVs)** Left to right: freshwater jellyfish (*Craspedacusta sowerbyi*), long-horned beetle (*Anoplophora glabripennis*), tadpole shrimp (*Lepidurus arcticus*), tube-eye fish (*Stylephorus chordatus*).

Raw FASTA for EFVs recovered via DIGS are [**here**](https://github.com/giffordlabcvr/Flavivirus-GLUE-EVE/tree/master/sources/fasta-digs-eve).

Sequence-associated data in tabular format are [**here**](https://github.com/giffordlabcvr/Flavivirus-GLUE-EVE/blob/master/tabular/eve/efv-side-data.tsv).
 
The tabular files contain information about the genomic locations of EFVs.
All data pertaining to this screen are included in this repository.

- The complete list of **vertebrate** genomes screened can be found [**here**](https://github.com/giffordlabcvr/Flavivirus-GLUE-EVE/blob/master/digs/vertebrate-genomes-screened.csv).
- The complete list of **invertebrate** genomes screened can be found [**here**](https://github.com/giffordlabcvr/Flavivirus-GLUE-EVE/blob/master/digs/invertebrate-genomes-screened.csv).
- The set of **flavivirus** polypeptide sequences used as probes can be found [**here**](https://github.com/giffordlabcvr/Flavivirus-GLUE-EVE/blob/master/digs/flavi-probes.faa).
- The final set of **flavivirus** and **EFV** polypeptide sequences used as references can be found [**here**](https://github.com/giffordlabcvr/Flavivirus-GLUE-EVE/blob/master/digs/flavi-references.faa).
- Input parameters for screening using the [**DIGS tool**](https://giffordlabcvr.github.io/DIGS-tool/) can be found [**here**](https://github.com/giffordlabcvr/Flavivirus-GLUE-EVE/blob/master/digs/efv-screen-digs.ctl).

* * * * *

## Paleovirus Reference Sequences

We constructed reference sequences for EFVs using alignments of EFV sequences derived from the same initial germline colonisation event – i.e., orthologous elements in distinct species, and paralogous elements that have arisen via intragenomic duplication of EFV sequences.

EFV consensus/reference FASTA is [**here**](https://github.com/giffordlabcvr/Flavivirus-GLUE-EVE/tree/master/sources/fasta-refseqs-eve).

Tabular formatted metadata for EFV reference sequences is [**here**](https://github.com/giffordlabcvr/Flavivirus-GLUE-EVE/blob/master/tabular/eve/efv-refseq-side-data.tsv).

* * * * *

### Nomenclature for EFVs

We have applied a systematic approach to naming endogenous flavivirids (EFVs), following a convention developed for [endogenous retroviruses](https://retrovirology.biomedcentral.com/articles/10.1186/s12977-018-0442-1). Each individual EFV locus was assigned a unique identifier (ID) constructed from several components, each of which refers to a property of the locus.

![EFV Nomenclature](./images/efv-nomenclature.png)

The first component is the classifier ‘EFV’ (endogenous flavivirid).

The second component is a composite of two distinct subcomponents separated by a period:

(i) the name of the EFV group;  
(ii) a numeric ID that uniquely identifies the insertion. The numeric ID is an integer that identifies a unique insertion locus that arose as a consequence of an initial germline infection. Thus, orthologous copies in different species are given the same number.

The third component of the ID defines the set of host species in which the ortholog occurs.

* * * * *

* * * * *