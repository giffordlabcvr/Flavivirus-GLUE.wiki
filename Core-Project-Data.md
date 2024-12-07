## Overview

The Flavivirus-GLUE **core project** provides a minimal set of essential data components for performing comparative analysis.

The data items included in the core project are:

1. A set of flavivirus genome feature definitions covering all genera.
2. An annotated reference genome sequence for each flavivirus genus (i.e. one species per genus)
3. A hierarchically arranged set of multiple sequence alignments representing sequence homology among flavivirus reference sequences.

## Genome Features

We defined a [**standard set of genome features**](https://github.com/giffordlabcvr/Flavivirus-GLUE/blob/master/tabular/core/features.tsv) for flavivirids, reflecting current knowledge, and [incorporated this information into Flavivirus-GLUE](https://github.com/giffordlabcvr/Flavivirus-GLUE/blob/master/glue/build/core/flaviviridaeFeatures.glue).

Currently, four flavivirid genera are recognised: *Pegivirus*, *Pestivirus*, *Hepacivirus* and *Flavivirus*.

These genera contain viruses that have monopartite genomes ~10 kilobases (Kb) in length and encoding one or more large polyproteins that are co- and post-translationally cleaved to generate mature virus proteins. The structural proteins of the virion - capsid (C), premembrane (prM) and envelope (E) - are encoded toward the 5’ end of the genome, while genes encoding non-structural (NS) proteins are located further downstream.

![HCV genome](./images/hcv-genome.png)

> **HCV Genome Features** A schematic representation of the hepatitis C virus (HCV) genome. C=capsid; E=envelope; NS=non-structural; Kb=kilobases

A diverse variety of novel 'flavivirid-like' virus species have been described over recent years.
 
Most of these newly identified viruses have yet to be incorporated into official taxonomy.

They exhibit a much greater range of variation in genome structure than is found among representatives of officially recognised flavivirid genera, with genome sizes ranging up to 20Kb, and one novel group – the Jingmenviruses – comprises viruses with genomes that are segmented rather than monopartite.

* * * * *

## Sequence Data

The sequence data in this project are organised into multiple distinct sources.

Each source contains data in either GenBank XML or plain FASTA format.

The type of data is indicated by the name of the source (all GenBank XML sources contain 'ncbi' in the name).

GenBank XML files are imported into this project directly from [**NCBI GenBank**](https://www.ncbi.nlm.nih.gov/genbank/) using [an appropriately configured](https://github.com/giffordlabcvr/Flavivirus-GLUE/blob/master/modules/core/flaviviridaeNcbiReferenceImporter.xml) version of GLUE's **GenBank importer module**.

The core Flavivirid-GLUE project contains a single NCBI-derived source - [**ncbi-refseqs**](https://github.com/giffordlabcvr/Flavivirus-GLUE/tree/master/sources/ncbi-refseqs) - that contains 'master reference' genome sequences for each flavivirid species included in this project.

Where possible, we prefer to use sequences obtained via GenBank since it represents the principle source of published nucleotide sequence data.

However, FASTA sources can also be used in GLUE, making it straightforward to expand private instances of this GLUE project with unpublished sequences.

Genbank sequences are uniquely identified within GLUE projects by their GenBank accession numbers.  
Sequences included in this project are linked to [**auxiliary data in tabular format**](https://github.com/giffordlabcvr/Flavivirus-GLUE/blob/master/tabular/core/flavi-ncbi-refseqs-side-data.tsv).

We defined 'master' reference sequences to represent recognised flavivirid genera/subgenera, as follows:

#### **Subgroups of Genus *Flavivirus***

- **_*Mosquito-borne flavivirus group 2*_**: Yellow fever virus 1 ([**NC_002031**](https://www.ncbi.nlm.nih.gov/nuccore/NC_002031))
- **_*Mosquito-borne flavivirus group 1*_**: Dengue virus 1 ([**NC_001477**](https://www.ncbi.nlm.nih.gov/nuccore/NC_001477))
- **_*Tick-borne flaviviruses*_**: Powassan virus ([**NC_003687**](https://www.ncbi.nlm.nih.gov/nuccore/NC_003687))
- **_*No-known vector group 1*_**: Apoi virus ([**NC_003676**](https://www.ncbi.nlm.nih.gov/nuccore/NC_003676))
- **_*No-known vector group 2*_**: Sokuluk virus ([**NC_026624**](https://www.ncbi.nlm.nih.gov/nuccore/NC_026624))
- **_*Dual-host insect-specific flavivirus group*_**: Lammi virus ([**NC_024806**](https://www.ncbi.nlm.nih.gov/nuccore/NC_024806))
- **_*Mpulungu flavivirus group*_**: Mpulungu flavivirus ([**LC582740**](https://www.ncbi.nlm.nih.gov/nuccore/LC582740))
- **_*Classical insect-specific flavivirus group*_**: Kamiti river virus ([**NC_005064**](https://www.ncbi.nlm.nih.gov/nuccore/NC_005064))
- **_*Crustacean flavivirus group*_**: Crangon crangon flavivirus ([**MK473878**](https://www.ncbi.nlm.nih.gov/nuccore/MK473878))

#### **Other *Flaviviridae* genera**

- **_*Tamanavirus*_**: Tamana bat virus ([**NC_003996**](https://www.ncbi.nlm.nih.gov/nuccore/NC_003996))
- **_*Jingmenvirus*_**: Jingmen tick virus segment 1 ([**NC_024113**](https://www.ncbi.nlm.nih.gov/nuccore/NC_024113))
- **_*Jingmenvirus*_**: Jingmen tick virus segment 3 ([**NC_024114**](https://www.ncbi.nlm.nih.gov/nuccore/NC_024114))
- **_*Pestivirus*_**: Bovine viral diarrhea virus 1 ([**NC_001461**](https://www.ncbi.nlm.nih.gov/nuccore/NC_001461))
- **_*Pesti-like 1 (PL2)*_**: Soybean cyst nematode virus 5 ([**NC_024077**](https://www.ncbi.nlm.nih.gov/nuccore/NC_024077))
- **_*Pesti-like 2 (PL2)*_**: Shuangao lacewing virus 2 ([**NC_028373**](https://www.ncbi.nlm.nih.gov/nuccore/NC_028373))
- **_*Hepacivirus*_**: Hepatitis C virus ([**NC_004102**](https://www.ncbi.nlm.nih.gov/nuccore/NC_004102))
- **_*Pegivirus*_**: Human pegivirus 2 ([**NC_027998**](https://www.ncbi.nlm.nih.gov/nuccore/NC_027998))

We explicitly defined the locations of genome features on master reference sequences using GLUE commands ([see **here**](https://github.com/giffordlabcvr/Flavivirus-GLUE/blob/master/glue/build/core/flaviviridaeExplicitFeatureLocations.glue)).

* * * * *

## Multiple Sequence Alignments

In GLUE, a 'constrained MSA' is an multiple sequence alignment (MSA) in which the coordinate space is defined by a selected reference sequence. Where alignment members contain insertions relative to the reference sequence, the inserted sequences are recorded and stored (i.e. sequence data is never deleted).

GLUE projects have the option of using a data structure called an **alignment tree** to link constrained MSAs representing different taxonomic levels, and we've used this approach in Flavivirus-GLUE.

![Alignment tree concept](./images/flavi-msa-tree.jpg)

> The schematic figure above shows the '**alignment tree**' data structure currently implemented in **Flavivirus-GLUE**. For the highest taxonomic levels (i.e. at the root) we aligned only the most conserved regions of the genome, whereas for the lower taxonomic levels (i.e. within and below genus level) we aligned complete coding sequences.  We used an alignment tree data structure to link these alignments, via a set of common reference sequences. The root alignment contains reference sequences for major clades, whereas all children of the root inherit at least one reference from their immediate parent. Thus, all alignments are linked to one another via our chosen set of master reference sequences.

Alignments in the project include:

1. A ‘[**root**](https://github.com/giffordlabcvr/Flavivirus-GLUE/blob/master/alignments/root/flaviviridae-root.fna)’ alignment (i.e. family-level) constructed to represent homology between the two largest subgroupings in the *Flaviviridae*.

2. ‘[**major-lineage**](https://github.com/giffordlabcvr/Flavivirus-GLUE/tree/master/alignments/internal/major-lineage)’ alignments constructed to represent proposed homologies between representative members of major *Flaviviridae* lineages.

3. ‘[**minor-lineage**](https://github.com/giffordlabcvr/Flavivirus-GLUE/tree/master/alignments/internal/minor-lineage)’ alignments constructed to represent proposed homologies between representative members of 'minor' *Flaviviridae* lineages.

4. ‘[**genus-level**](https://github.com/giffordlabcvr/Flavivirus-GLUE/tree/master/alignments/internal/genus/)’ alignments constructed to represent proposed homologies between the genomes of representative members of specific flavivirid genera.

5. ‘[**subgenus-level**](https://github.com/giffordlabcvr/Flavivirus-GLUE/tree/master/alignments/internal/subgenus/)’ alignments constructed to represent proposed homologies between the genomes of representative members of specific flavivirid subgenera.

* * * * *
