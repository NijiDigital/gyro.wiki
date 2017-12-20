## Tasks to run during development:

* Always start with a `bundle install` to ensure all gems are installed
* Use `bundle exec rspec` to run the tests
* Use `bundle exec rubocop` to check for code styling (ensure your Ruby code uses consistent styling)
* When creating a PR, make sure you add an entry to the `CHANGELOG.md` file to describe your changes and credit yourself for the work

## Task for release (reserved for admins of the project)

* Update the version in `version.rb`
* Update the CHANGELOG.md header
* Run `bundle exec rspec` & `bundle exec rubocop`
* `gem build gyro.gemspec`
* `gem install gyro-x.y.z.gem`
* Quickly test the gem in practice, especially `gyro --version`
* Make a GIT tag
* Make a [GitHub Release](https://github.com/NijiDigital/gyro/releases/new), copy/pasting the entries in the CHANGELOG for that version
* `gem push gyro-x.y.z.gem`