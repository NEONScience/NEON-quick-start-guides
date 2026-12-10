|Table 1|Table 2|Join by field(s)|
|------------------------|------------------------|-------------------------------|
ict\_macroinvertebrateSampleMetadata|ict\_perSampleTaxonomy|dnaSampleID
ict\_invertebrateTaxonTableLabSummary|ict\_invertebrateSampleMetadata|codeVersion
ict\_invertebrateTaxonTableLabSummary|ict\_invertSampleMetadataStandard|codeVersion
inv\_fieldData|ict\_macroinvertebrateSampleMetadata|Requires intermediate table: join via inv_dnaExtraction table in DP1.20126.001
inv\_fieldData|inv\_dnaExtraction|geneticSampleID
ict\_metabarcodeStandardTaxon|inv\_dnaExtraction|geneticSampleID
inv\_dnaExtraction|ict\_macroinvertebrateSampleMetadata|dnaSampleID
