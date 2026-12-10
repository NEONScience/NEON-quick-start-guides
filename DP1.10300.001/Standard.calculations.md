The taxon and location tables are not included in the download package; each record in a taxon type table (e.g., tax_small_mammal) provides URLs to them (Figure 1). Download the Backbone taxonomy data product and then use the URLs it contains to download the taxon and taxon location tables of interest. The `neonOS` R package contains a wrapper function, `getTaxonBackbone()`, to do this conveniently. For example, to get the mammal taxon tables for the Harvard Forest and Wind River Experimental Forest sites:

```
library(neonOS)
smam <- getTaxonBackbone(taxonType="SMALL_MAMMAL", 
                         site=c("HARV","WREF"), 
                         token=<your NEON token here>)
```

taxonID is unique only within a taxon type: the same organism can have different taxonIDs in different taxon types, and the same taxonID can be used in more than one taxon type for different organisms. Join observational data to the taxon table for the taxon type that the observational data product uses, and when combining taxon tables across taxon types, record which taxon type each table came from (e.g., from the name of the table that referenced it) and join on taxon type plus taxonID, never on taxonID alone.
