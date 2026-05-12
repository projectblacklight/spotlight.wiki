Institutions use a range of approaches to add items to Spotlight exhibits. Most implementations fall into one of the following patterns, depending on local infrastructure, metadata practices, and staffing.


## Loading Sample Items for Testing

If you are new to Spotlight and setting up your first instance, you can load a sample set of records using the `rake spotlight:fixtures` task.

This provides a small set of example items so you can:

- Explore how exhibits behave with content  
- Test features such as widgets, pages, and search functionality  


## 1. Manual Item Creation (No Repository Integration)

**Examples:** [Cornell](https://wiki.lyrasis.org/display/SPOTLIGHT/Cornell)  

### Overview
Items are created directly within Spotlight by curators, either one at a time or in bulk using a CSV file.

### Typical Workflow
- Upload images or provide publicly accessible image URLs  
- Enter metadata manually using default and exhibit-specific fields  
- Optionally bulk upload items via CSV  
- Edit items and metadata directly in Spotlight as needed  

### Best Suited For
- Exhibits with a relatively small number of items  
- Projects without an existing repository integration  
- Rapid or lightweight exhibit creation  

### Considerations
- Metadata consistency depends on curator practices  
- Faceting may be limited without controlled vocabularies  
- Content is managed entirely within Spotlight  

## 2. Repository Integration with Direct Identifier-Based Ingest

**Examples:** [Stanford](https://wiki.lyrasis.org/display/SPOTLIGHT/Stanford)  

### Overview
Items are pulled into Spotlight directly from a single repository using unique identifiers, with metadata mapped for display and faceting.

### Typical Workflow
- Select or reference items from a repository using IDs  
- Ingest items into Spotlight via an integration layer  
- Map selected metadata fields for faceting and browsing  
- Reindex items to reflect updates from the repository  

### Best Suited For
- Institutions with a centralized repository  
- Consistent metadata practices  
- Exhibits that rely on repository-managed content  

### Considerations
- Requires integration with repository systems  
- Faceting is stronger when metadata is well-structured  
- Some configuration needed to map fields appropriately  

## 3. Aggregated Metadata Pipeline (Multi-System Harvesting)

**Examples:** [Harvard](https://wiki.lyrasis.org/display/SPOTLIGHT/Harvard)  

### Overview
Metadata is aggregated from multiple source systems, transformed into a common schema, and harvested into Spotlight.

### Typical Workflow
- Aggregate metadata from multiple cataloging systems  
- Normalize metadata into a shared schema (e.g., MODS)  
- Create sets of records for ingest  
- Harvest records into Spotlight via OAI-PMH or similar  
- Reharvest to reflect updates  

### Best Suited For
- Institutions with multiple source systems  
- Complex or federated metadata environments  
- Exhibits drawing from diverse collections  

### Considerations
- Metadata transformation can introduce inconsistencies  
- Faceting may be challenging across heterogeneous data  
- Updates are often not automatic  

## 4. IIIF-Based Collection Ingest with External Metadata

**Examples:** [Princeton](https://wiki.lyrasis.org/display/SPOTLIGHT/Princeton)  

### Overview
A IIIF manifest defines the set of items in an exhibit, while metadata is retrieved separately from a repository endpoint and mapped into Spotlight.

### Typical Workflow
- Select a collection via IIIF manifest  
- Use the manifest to define which items are included  
- Retrieve item-level metadata from a separate endpoint (e.g., JSON-LD/RDF)  
- Map and index metadata for display and faceting  
- Sync updates via reindexing or event-based triggers  

### Best Suited For
- Institutions using IIIF as a core access layer  
- Collections already exposed via manifests  
- Environments with developer support for custom integration  

### Considerations
- Requires custom development for metadata mapping  
- Ongoing maintenance of indexing and field mappings  
- Greater flexibility, but higher complexity  

## 5. Hybrid Approaches

**Examples:** [Harvard](https://wiki.lyrasis.org/display/SPOTLIGHT/Harvard), [Princeton](https://wiki.lyrasis.org/display/SPOTLIGHT/Princeton), [Stanford](https://wiki.lyrasis.org/display/SPOTLIGHT/Stanford)  

Many institutions combine approaches depending on the exhibit.

### Common Patterns
- Repository-based ingest for core collections + manual uploads for supplemental content  
- IIIF or API-based ingest + curator-added metadata in Spotlight  
- Small exhibits built manually, larger ones using repository integrations  

## Choosing an Approach

When deciding how to add items to Spotlight at your institution, consider:

- Do you have a repository or API you can integrate with?  
- How consistent is your metadata across systems?  
- Do you need faceting and structured browsing?  
- What level of technical support is available?  
- How many items will exhibits typically include?  

If you’re unsure where to start, reviewing the examples above or reaching out to institutions using a similar approach can be helpful.