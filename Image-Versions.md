Spotlight comes with 3 configured image versions out of the box.

### Full Image
The original

### Thumb
A scaled image (maintaining aspect ratio) that is 400 pixels on the longest edge.

### Square
A 100 pixel by 100 pixel square crop of the image.


## Defining new versions
You can define new image versions in an initializer in your application.

```ruby
# in config/initializers/some_initializer.rb
Spotlight::ImageDerivatives.spotlight_image_derivatives << {
  version: :my_local_version,
  field: :my_local_version_solr_field_ssm,
  lambda: lambda {|_|
    version :my_local_version do
      process :resize_to_fill => [150,150]
    end
  }
}
```

When non-repository items are uploaded they will get this new (150x150 pixel square crop) derivative created and indexed into solr.  You could then configure this new version to be the thumbnail used around the Blacklight UI by adding `config.index.thumbnail_field = :my_local_version_solr_field_ssm` to your Blacklight configuration.

Anything in the lambda will be applied as a [CarrierWave version](https://github.com/carrierwaveuploader/carrierwave#adding-versions). You can read more about how to process different versions on their [GitHub](https://github.com/carrierwaveuploader/carrierwave).