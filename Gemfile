# frozen_string_literal: true

ruby file: ".ruby-version"

source "https://rubygems.org"

group :quality do
  gem "caliber", "~> 0.102"
  gem "git-lint", "~> 12.0"
  gem "reek", "~> 6.7", require: false
  gem "simplecov", "~> 1.4", require: false
end

group :development do
  gem "rake", "~> 13.4"
end

group :test do
  gem "capybara", "~> 3.40"
  gem "cuprite", "~> 1.0"
  gem "launchy", "~> 3.0"
  gem "rack-test", "~> 2.1"
  gem "rackup", "~> 2.1"
  gem "refinements", "~> 15.0"
  gem "rspec", "~> 3.13"
  gem "webrick", "~> 1.9"
end

group :tools do
  gem "amazing_print", "~> 3.0"
  gem "debug", "~> 1.13"
  gem "irb-kit", "~> 3.0"
  gem "repl_type_completor", "~> 0.1"
end
