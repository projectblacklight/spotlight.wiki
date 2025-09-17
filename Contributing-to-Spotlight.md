Spotlight is a Rails engine and needs to be used in the context of a Rails application. We use [engine_cart](https://github.com/cbeer/engine_cart) to create an internal test application.

Spotlight uses Solr as part of its integration tests. We use [solr_wrapper](https://github.com/cbeer/solr_wrapper) to manage the Solr instance used for development and test, using the Solr schema and configuration [distributed with the project](https://github.com/projectblacklight/spotlight/tree/main/solr_conf/conf).

Our `rake ci` and `rake spotlight:server` tasks use engine_cart and Solr automatically, but you can refer to [engine_cart](https://github.com/cbeer/engine_cart) and [solr_wrapper](https://github.com/projecthydra/solr_wrapper) documentation to work with these tools outside of those rake tasks.

## Prerequisities

1. Ruby (3.2.0 or greater)
2. Java (11 or greater; 17 is recommended by solr docs for solr 9) *for Solr*
3. ImageMagick (http://www.imagemagick.org/script/index.php) due to [carrierwave](https://github.com/carrierwaveuploader/carrierwave#adding-versions)

## One time setup

1. Install the prerequisites above.
2. Clone the spotlight git repo; `cd` in.
4. Install gems used by spotlight: `$ bundle install`.

Note: if your system is confused by conflicting gem versions, you may need to add "bundle exec" to the beginning of each command, e.g. `$ bundle exec rake engine_cart:generate`.  This ensures the command is run in the context of bundler's gem version management.

## Running the test app (one command)

The spotlight:server rake task will build a Spotlight-based application, start Solr, and run the built-in rails server.
```
$ rake spotlight:server
```

Spotlight is now running at [[http://localhost:3000|http://localhost:3000]].

[engine_cart](https://github.com/cbeer/engine_cart) builds the testing rails app at spec/internal by default.

Solr will run at [[http://localhost:8983/solr/blacklight-core|http://localhost:8983/solr/blacklight-core]] by default.

If you wish to work with the testing rails app independently of Solr, see below.

## Running the test app (separate commands)

### Run Solr

Spin up solr (in a new tab or window):
```
$ solr_wrapper
```

Reset solr to pristine state (e.g. remove Solr docs, core, etc):
```
$ solr_wrapper clean
```

#### Gotcha

Sometimes solr doesn't shut down properly.  You can check by seeing if solr is running:
```
$ ps -eaf | grep solr
```

### Generate the test app

Create a spotlight app for testing:
```
$ rake engine_cart:generate
```

Create an initial admin with [default credentials](https://github.com/projectblacklight/spotlight/blob/5f70b00284167f118ba809f6f803126509f4a0ee/lib/tasks/spotlight_tasks.rake#L20-L21):
You will need an initial admin user:
```
$ cd .internal_test_app
$ rake spotlight:seed_admin_user
```

To delete the test app before regenerating it:
```
$ rake engine_cart:clean
```
Or simply remove the `.internal_test_app` directory

### Run the test app
You can run the app via foreman (it will show css output) with

```
$ cd .internal_test_app
$ bin/dev
```
Spotlight will be running at [[http://localhost:3000|http://localhost:3000]].

Note that the testing app expects Solr to be running.

If you want to set breakpoints for interactive debugging, it's probably easier to use `bin/rails s`. Check the Procfile in .internal_test_app for other processes


#### Spotlight fixtures
You may want to add the Spotlight fixtures to Solr:

```
$ rake spotlight:fixtures
```

To delete the solr index
```
rails c
> Blacklight.default_index.connection.delete_by_query "*:*"
> Blacklight.default_index.connection.commit
```

## Running the tests

The ci rake task will build a Spotlight-based application, start Solr, run the tests, and then shut down Solr when the tests are finished. Solr should not be running already when you run the tests.

```
$ rake ci
```

If you already have solr running and want to run the tests, first you have to either run the dev server to dynamically compile the assets, or you have to compiled them directly via `cd .internal_test_app && rake spec:prepare && cd -`. Delete them again with `rake assets:clobber`
```
$ rspec
```

## Running RuboCop

[RuboCop](https://github.com/bbatsov/rubocop) is used to enforce consistent coding style, and is part of the Spotlight continuous integration build.

```
$ rubocop
```

## Making your changes

* Fork the project. Contributors can skip this step and use the project directly.
* Start a feature/bugfix branch.
* Commit and push until you are happy with your contribution.
* Make sure to add tests for it. This is important so we don't break it in a future version unintentionally.
* After making your changes, be sure to run the tests to make sure everything works.
* Make sure your changes pass [RuboCop](https://github.com/bbatsov/rubocop).
* Submit your change as a [[Pull Request|http://help.github.com/pull-requests/]].
