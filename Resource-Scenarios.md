## Uploaded resources

Spotlight allows curators to create new exhibit-specific objects with an image and basic descriptive metadata.


### Exhibit-specific metadata fields

Exhibit-specific metadata fields are also available for uploaded resources. Curators can add new fields. 

### Configuring uploaded metadata

The Spotlight-based application can provide default fields for exhibit-specific resources. Unlike exhibit-specific fields, these fields can map to fields in Solr that may also be used by external indexing processes. 

```
    # Defaults to the blacklight_config.index.title_field:
    Spotlight::Engine.config.upload_title_field = nil # OpenStruct.new(...)

    Spotlight::Engine.config.upload_fields = [
      OpenStruct.new(field_name: :spotlight_upload_description_tesim, label: "Description", form_field_type: :text_area),
      OpenStruct.new(field_name: :spotlight_upload_attribution_tesim, label: "Attribution"),
      OpenStruct.new(field_name: :spotlight_upload_date_tesim, label: "Date")
    ]
```

These fields will be automatically added as metadata fields on the search results page (TODO: double check this; it may just show up as a curator option).

### Uploading resources

### Batch upload


## Pre-indexed resources

## On-demand resource indexing