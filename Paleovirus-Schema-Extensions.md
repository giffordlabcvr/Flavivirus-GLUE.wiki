The paleovirus component of **Flavivirid-GLUE** extends GLUE's [core schema](http://glue-tools.cvr.gla.ac.uk/#/coreSchema) to allow the capture of EFV-specific data. 

These schema extensions are defined in [this file](https://github.com/giffordlabcvr/Flavivirus-GLUE-EVE/blob/master/glue/build/eve/efvSchemaExtensions.glue) and comprise two additional tables: 'locus_data' and 'refcon_data'. Both tables are linked to the main 'sequence' table via the 'sequenceID' field.

The **'locus_data'** table contains EFV locus information: e.g. species, assembly, scaffold, location coordinates.

The **'refcon_data'** table contains summary information for individual EFV insertions. It refers to the reference sequences constructed to represent each insertion, which reflect our best efforts to reconstruct progenitor virus sequences as they might have looked when they initially integrated into the germline of ancestral species.
