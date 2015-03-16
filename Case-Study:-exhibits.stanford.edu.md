## Exhibit Requests app

- creates a new Solr collection using a base solr configuration,
- creates a new MySQL database,
- prepares to deploy the application using Capistrano (copying secrets, etc),
- deploys the application using Capistrano,
- symlinks the application into the web server's document root and configures the application (using a .htaccess file) for Sub-URI deployment,
- performs initial seed indexing (if requested), and
- sends a notice to the curator that the exhibit was successfully created.

## Exhibit application

All exhibits currently share a [common template application](https://github.com/sul-dlss/sul-exhibits-template) that provides some Stanford-specific configuration and behaviors. 

### PURL indexing

We're implemented [on-demand resource indexing](https://github.com/sul-dlss/spotlight/wiki/Resource-Scenarios#on-demand-resource-indexing) for [PURL](http://purl.stanford.edu) resources. This indexing uses the same indexing logic that we use when indexing digital resources into [SearchWorks](http://searchworks.stanford.edu).

The curator can provide a list of digital object (or collection) identifiers and the application will index the items.

Resources:

- [Spotlight configuration](https://github.com/sul-dlss/sul-exhibits-template/blob/master/config/initializers/spotlight_initializer.rb#L1)
- [form.html.erb](https://github.com/sul-dlss/sul-exhibits-template/blob/master/app/views/purl_resources/_form.html.erb)
- [PurlResource](https://github.com/sul-dlss/sul-exhibits-template/blob/master/app/models/purl_resource.rb)
- [Spotlight::Resources::Purl](https://github.com/sul-dlss/spotlight-dor-resources/blob/master/app/models/spotlight/resources/purl.rb)

### SUL Embed viewer

Instead of using the OpenSeaDragon viewer against our image content directly, we consume an oEmbed-based service that provides embed code for SUL resources. We use the Blacklight configuration in our `CatalogController` to add a show partial:

```ruby
# https://github.com/sul-dlss/sul-exhibits-template/blob/master/app/controllers/catalog_controller.rb#L49
class CatalogController ...
  configure_blacklight do |config|
     ...
     config.show.oembed_field = :url_fulltext
     config.show.partials.insert(1, :osd_or_embed)
     ...
  end
end
```

The `oembed` partial is provided by [blacklight-oembed](https://github.com/sul-dlss/blacklight-oembed), and it renders the embeddable representation of the URL in the `url_fulltext` field in Solr.
