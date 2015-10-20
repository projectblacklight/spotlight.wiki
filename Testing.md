## Prerequisities

1. Ruby (2.2.0 or greater)
2. Java (7 or greater) *for Solr*
3. ImageMagick (http://www.imagemagick.org/script/index.php) due to [carrierwave](https://github.com/carrierwaveuploader/carrierwave#adding-versions)
4. PhantomJS (https://github.com/teampoltergeist/poltergeist#installing-phantomjs) - for testing JavaScript

See [[Contributing to Spotlight|Contributing-to-Spotlight]] for instructions on how to set up Spotlight for testing.

## Gotcha

Sometimes jetty doesn't shut down properly.  You can check by seeing if jetty is running:
```
$ ps -eaf | grep jetty
```

If there is a jetty process running, you can stop it (from the top directory of the project) with
```
$ rake jetty:stop
```
If you work on other projects that also use jetty, you may find yourself with a jetty process from another app running, which can cause all sorts of oddities (since it might have incompatible data and give you odd behavior instead of a straight up exception).  If you don't know which particular jetty is running, you can use the nuclear option and kill them all:

```
$ pkill -f jetty
```
## Run all the tests

The ci rake task will build a Spotlight-based application, start Solr, run the tests, and then shut down Solr when the tests are finished. Solr should not be running already when you run the tests.

From the top-level directory:
```
$ rake jetty:stop
$ rake ci
```

Note that this is the default rake task, so this also works (if jetty is already stopped):
```console
$ rake
```

## Run a single test, or all the tests in a file

1. jetty must be running (see [[Contributing to Spotlight|Contributing-to-Spotlight]] for info on how to start, stop and configure jetty).
2. You must set ENV variable TEST_JETTY_PORT to use the running Solr, which is at port 8983

```
$ TEST_JETTY_PORT=8983 rspec spec/features/javascript/feature_page_admin_spec.rb:86
```

Note that the example above is for a single test at line 86 in the indicated file. 
To run all the tests in the file:

```
$ TEST_JETTY_PORT=8983 rspec spec/features/javascript/feature_page_admin_spec.rb
```

Don't forget to stop jetty when you're done testing!

## Run all the tests except JavaScript ones

Create a .rspec file in the top directory of the project with this:

```
--tag ~js
```

This tells rspec to ignore tests with the js tag.  (This is also how the rake tasks are configured to run on travis.)

Run the tests, per usual: `$ rake`

## Run only the JavaScript tests

Create a .rspec file in the top directory of the project with this:

```
--tag js
```

This tells rspec to only run tests with the js tag.
Run the tests, per usual: `$ rake`

## Run only Rubocop without tests
```
bundle exec rake rubocop
```

