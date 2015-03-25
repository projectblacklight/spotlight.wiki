In this scenario, a group wants to assemble and present photographs, primary documents, newspaper clippings, and oral and written narratives. They have some material already created in collection management software, but expected to add additional material directly into the application.

## Getting started

To quickly evaluate spotlight, they use Docker and the [docker-spotlight](https://github.com/cbeer/docker-spotlight) bundle to spin up a new Spotlight application. The generated application is bare-bones and only supports item uploads with exhibit-specific fields.

![screen shot 2015-03-25 at 8 07 09 am](https://cloud.githubusercontent.com/assets/111218/6827804/fbb88870-d2c6-11e4-93c9-c5442ac19dfd.png)

## Adding exhibit-specific fields

In addition to a file and a title, (out-of-the-box) Spotlight offers three default fields for exhibit-specific items: description, attribution and date.

![screen shot 2015-03-25 at 8 10 31 am](https://cloud.githubusercontent.com/assets/111218/6827800/f3bc127c-d2c6-11e4-9e26-56fef84362fd.png)

The curator decides two additional fields would be useful for evaluating Spotlight. They create a field for "Narrative type", and make it a "controlled vocabulary" field. This will allow the value to show up as facets on the home page and as part of the search experience.

![screen shot 2015-03-25 at 8 12 09 am](https://cloud.githubusercontent.com/assets/111218/6827794/ec51a132-d2c6-11e4-8272-5242aec4bb07.png)

![screen shot 2015-03-25 at 8 13 50 am](https://cloud.githubusercontent.com/assets/111218/6827791/e8ee81a4-d2c6-11e4-99af-08d3bf302321.png)

The curator also adds a location field, leaving it as a free-form text field for now, and hoping to automatically process the data into machine-readable geographies in the future.

## Bulk loading as CSV



## Single item upload

## (Thinking about) repository integration