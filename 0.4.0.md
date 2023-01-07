# wcmc_components - version 0.4.0

Features:
- Import csv files as database records
- Add filterable tables for the UI, with modals and csv export

## Getting up and running
* bundle
* yarn install

Terminal 1:
* rails s

Terminal 2:
* webpack-dev-server

## Running Tests
Terminal 3:
* yarn test

This will run all tests in `**.spec.js` files contained within the `components` file.
The tests run using Jest and will re-run within the terminal on saved changes. Console logs are printed into the terminal.

If you are using imports from node_modules, make sure to add the modules (as exceptions) to transformIgnorePatterns in package.json, to make sure these are transpiled.

Also, if verbose is set to true for yarn test, often console logs are overwritten in the terminal when using --watchAll. Another solution to the missing logs is to do a single test run (remove --watchAll)

## How to Use the WcmcComponents Table Engine

### About the `WcmcComponents` gem

The WcmcComponents module has three sub-modules:

- **WcmcComponents::Filterable** can be included in an ActiveRecord class to provide it with methods to query the database and apply filters, sorting and serialization. Its main entrypoint is the `#paginate` method, which serves filtered, sorted data from that ActiveRecord class in the format expected by the FilterableTable component.
- **WcmcComponents::Loadable** provides the ability to import data into a DB table from a CSV.
- **WcmcComponents::Engine** is a [Rails engine](https://guides.rubyonrails.org/engines.html) which can be mounted in a host application to automatically provide two new routes and controller actions, which can be seen in `wcmc_components/config/routes.rb`. Each mounted Engine provides a table route and a download route; the Engine can be mounted as many times as you like, but each requires registration in `config/initializers/wcmc_components.rb` as detailed below.

### Add gem(s) to project

**Update the [reusable components wiki page](https://github.com/unepwcmc/wiki/wiki/Reusable-Component-List) with your app and components versions**

in Gemfile add either:

* gem 'wcmc_components', '~> 0.3.0', source: "https://gem-server.unep-wcmc.org/"

or to use local code cloned into web-components

* gem 'wcmc_components', path: '../web-components/wcmc_components'

**For filterable table functionality you will also need to import a [compatible version](https://github.com/unepwcmc/wiki/wiki/Reusable-Component-Version-Compatibility) of the [wcmc-components vue library](https://github.com/unepwcmc/wcmc-components)**

### Decorate your model
In the model you want to display in a filter table add 

* include WcmcComponents::Filterable

and optionally configure columns using the table_column method, e.g.
*   table_attr :created_at, title: 'First Date'

```
# Add this method for each of the fields you want to display in the table
table_attr(
  :bip_indicator,            # the model attribute, either a database field or method on the model
  title: 'BIP Indicator',    # the title that will appear in the tables, modals, and csv files
  filter_on: true,           # if true, attribute will be filterable in UI table. Will only filter database fields
  type: 'single',            # if 'single', this is a field on this class, if 'multiple' it will take the :name field from associated records
  show_in_table: false,      # Show or hide the field in the UI table
  show_in_modal: true        # Show or hide the field in the modal
  show_in_csv: true          # Show or hide the table in the csv export. Default is null.  If null,
)                            # field will be shown if either show_in_table or show_in_modal are true

```

see app/models/country.rb as an example


### configure the engine

Mount the engine in your config/routes.rb by adding a line like:

*   mount WcmcComponents::Engine, at: "/countries", as: 'country_table'

Final step is to tell the engine which class to use for each mount point 
Create an intializer e.g. in config/initializers/table.rb containing the mappings 
```
WcmcComponents.routes_classes = {
  '/countries/' => 'Country',
  '/meas/' => 'Mea'
}

WcmcComponents.classes_show_page_format = {
  'Country' => '/country/%d/',
  'Mea' => '/moreComplicated/%d/format'
}
```

TODO: I think I should be able to figure these mappings automagically from the mount line but can't make this work (yet!)
Have now added a config for where the 'show' page url should be - this also might be able to be pulled out of routes with a bit of patience


### Add a controller and page for the component

An example index with props for an Example class:
```
# controllers/examples_controller.rb

class ExamplesController < ApplicationController
  def index
    @filterable_table_props = {
      attributes: Example.columns_to_json,
      endpoint: examples_table_path,
      endpoint_download: '/examples/download',
      filter_array: Example.attributes_to_json('filters'),
      legend_array: Example.attributes_to_json('legends'),
      options: {}
    }
  end
end
```

The options argument takes an object that with styling configuration ([see the front-end component wiki](https://github.com/unepwcmc/wcmc-components/wiki)).

Then initialise the Vue component in the view:
```
# views/examples/index.html.erb

<filterable-table
  class="p-10 md:px-20"
  :attributes="<%= @filterable_table_props[:attributes] %>"
  endpoint="<%= @filterable_table_props[:endpoint] %>"
  endpoint-download="<%= @filterable_table_props[:endpoint_download] %>"
  :filter-array="<%= @filterable_table_props[:filter_array] %>"
  :legend-array="<%= @filterable_table_props[:legend_array] %>"
  :options="<%= @filterable_table_props[:options] %>"
  :items-per-page="15"
>
```


## How to Use the WcmcComponents CSV Importer

Note: When importing an association, if a record is not found based on the csv string being parsed, the importer attempts to create the record. If the record being created has several required fields this will fail, so the associated record would need to be created before the import.

### Setting up your class for import

```
require 'wcmc_components'
class Project < ApplicationRecord
  include WcmcComponents::Loadable
  
  belongs_to :country
  
  # what property should we import this relation from in the csv loader
  # will default to the association_primary_key, which is usally 'id'
  # in this case, our csv will have a column called 'country' containing a string 'United Kingdon'
  # which is the country.name. Using this we could also import e.g. csvs with countries described by ISO3 etc.
  import_by country: :name

  # will import has_many and has_and_belongs_to_many from csv cell split with ;
  # e.g. www.foo.com;www.bar.net
  has_many :websites, dependent: :destroy
  import_by websites: :url

  has_and_belongs_to_many :managers, dependent: :destroy
  import_by manager: :email

  # We often receive CSVs with columns that, while meaningful to the spreadsheet creator, don't need to
  # be imported - you can list these here
  ignore_column :spurious
  ignore_column :irrelevant
  
end
```

### Importing the CSV data

CSV files must be located in the lib/data/seeds directory, or the test/seeds directory for testing.

Start the import with, e.g. ```Project.import```

With no arguments the importer will attempt to find a CSV with the downcased, pluralised version of the class name (without underscores).

You can specify a different file name, and specify the encoding of the CSV:
```Project.import('special_projects', 'iso-8859-1:utf-8')```


### Create migrations
TODO - improve these docs and provide examples in this repo
- Create a migration for your CSV
- Create a join table migration for fields with multiple values

### Create rake tasks
You will need to create a rake task that imports the CSV.

See tradehub-navigator repo for an example: https://github.com/unepwcmc/tradehub-navigator/blob/develop/lib/tasks/import_tools.rake
```
# lib/tasks/inport_tools.rake

require 'csv'

namespace :import do
  desc "Import CSV data into database"
  task :tools, [:csv_file] => [:environment] do |t, args|
    import_csv_file(args.csv_file)
    puts "CSV successfully imported"
  end

  def import_csv_file file
    Tool.import file, 'utf-8'
  end
end
```

## Publishing the gem
- Increase the version number in `version.rb`
- Update the change log `CHANGELOG.md`
- Commit your changes
- `cd wcmc_components`
- `gem build wcmc_components`
- Visit https://gem-server.unep-wcmc.org/ and upload 
