## Tasks to run during development:

### Setup

Always start with a `bundle install` to ensure all gems are installed

### Tests

Use `bundle exec rspec` to run the tests

### Code Style

Use `bundle exec rubocop` to check for code styling (ensure your Ruby code uses consistent styling)

### Pull Requests

* Make sure you add an entry to the `CHANGELOG.md` file to describe your changes and credit yourself for the work

## Task for release (reserved for admins of the project)

* Update the version in `version.rb`
* `gem build gyro.gemspec`
* `gem install gyro-x.y.z.gem`
* Quickly the gem in practice, especially `gyro --version`
* Make a GIT tag
* `gem push gyro-x.y.z.gem`
