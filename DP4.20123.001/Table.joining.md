|Table 1|Table 2|Join by field(s)|
|------------------------|------------------------|-------------------------------|
ict\_macroinvertebrateSampleMetadata|ict\_benthicPerSampleTaxonomy|dnaSampleID

ict\_taxonTableLabSummary|ict\_invertebrateSampleMetadata\_ITS|codeVersion
ict\_invertebrateTaxonTableLabSummary|ict\_benthicSampleMetadata|codeVersion
inv\_fieldData|ict\_macroinvertebrateSampleMetadata|Requires intermediate table: join via inv_dnaExtraction table in DP1.20126.001
inv\_fieldData|inv\_dnaExtraction|geneticSampleID
inv\_dnaExtraction|inv\_macroinvertebrateSampleMetadata|dnaSampleID