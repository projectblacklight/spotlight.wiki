# Testing Spotlight

## Prerequisities

1. Ruby (2.2.0 or greater)
2. Java (7 or greater) *for Solr*
3. ImageMagick (http://www.imagemagick.org/script/index.php) due to [carrierwave]|(https://github.com/carrierwaveuploader/carrierwave#adding-versions)
4. PhantomJS (https://github.com/teampoltergeist/poltergeist#installing-phantomjs) - for testing javascript

See [[Contributing to Spotlight|Contributing-to-Spotlight]] for instructions on how to set up Spotlight for testing.

## Gotcha

Sometimes Solr doesn't shut down properly.  You can check by seeing if jetty is running:  `$ ps -eaf | grep jetty`.   If there is a jetty process running, you can stop it with `$ rake jetty:stop` (from the top directory of the project).

## Run all the tests:

The ci rake task will build a Spotlight-based application and start Solr, run the tests, and then shut down Solr when the tests are finished. Solr should not be running already when you run the tests.

from top level directory:
```console
$ rake jetty:stop
$ rake ci
```

Note that this is the default rake task, so this also works (if jetty is already stopped):
```console
$ rake
```

## Run a single test, or all the tests in a file:

1. jetty must be running (See [[Contributing to Spotlight|Contributing-to-Spotlight]] for info on how to start, stop and configure jetty).
2. you must set ENV variable TEST_JETTY_PORT to use the running Solr, which is at port 8983

```console
TEST_JETTY_PORT=8983 rspec spec/features/javascript/feature_page_admin_spec.rb:86
```

Note the example above is for a single test at line 86 in the indicated file. 
To run all the tests in the file:

```console
TEST_JETTY_PORT=8983 rspec spec/features/javascript/feature_page_admin_spec.rb
```

3. don't forget to stop jetty when you're done testing.

## Run all the tests except javascript ones:

1. create a .rspec file in the top directory of the project with this:

```
--tag ~js
```

this tells rspec to ignore tests with the js tag.  (This is also how the rake tasks are configured to run on travis)

2.  run the tests, per usual: `rake`

## Run only the javascript tests

1. create a .rspec file in the top directory of the project with this:

```
--tag js
```

this tells rspec to only run tests with the js tag.

2.  run the tests, per usual: `rake`