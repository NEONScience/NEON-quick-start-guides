|Table 1|Table 2|Join by field(s)|
|------------------------|------------------------|-------------------------------|
ict\_zooplanktonSampleMetadata|ict\_perSampleTaxonomy|dnaSampleID
ict\_zooplanktonTaxonTableLabSummary|ict\_zooplanktonSampleMetadata|codeVersion
ict\_zooplanktonTaxonTableLabSummary|ict\_invertSampleMetadataStandard|codeVersion
zoo\_fieldData|ict\_zooplanktonSampleMetadata|Requires intermediate table: join via zoo_dnaExtraction table in DP1.20221.001
zoo\_fieldData|zoo\_dnaExtraction|geneticSampleID
zoo\_dnaExtraction|ict\_zooplanktonSampleMetadata|dnaSampleID
zoo\_dnaExtraction|ict\_invertSampleMetadataStandard|dnaSampleID