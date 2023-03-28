## 1.0.0 to 1.1.0

**Incomplete: please add more if you find them**

If the following doesn't work, work your way through the whole README.md and check that all the steps have been implemented, and add any missing steps to this documentation.

- add ```//= link wcmc_components_manifest.js``` to the config/manifest.json
- change ```table_attr``` to ```table_attribute```
- change ```Tool.attributes_to_json('filters')``` to ```Tool.table_filters_with_options.to_json```
- change ```Tool.attributes_to_json('legends')``` to ```Tool.table_legends_with_options.to_json```
- add ```add_form_methods_for_associated_records``` to filterable classes if they should be editable

## 0.4.0 to 1.0.0

- create a migration to add a boolean ```archived``` attribute to your table models
- replace ```#table_attr``` with ```#table_attribute```
- replace model attribute where table attribute is multiple with ```:'table_name.attribute'``` e.g.
```
table_attribute :'institution',
  type: 'multiple'

# becomes:
table_attribute :'institutions.name',
  type: 'multiple'
```
- add ```show_in_csv: true``` in table_attribute method for fields that should be included in csv export file
- override ```#table_show_path``` in your models if you want the show page to be shown in a modal rather than a page:
```
  def table_show_path; nil; end
```
- in controllers replace ```#attributes_to_json('filters')``` with ```#table_filters_with_options.to_json``` and ```#attributes_to_json('legends')``` with ```#table_legends_with_options.to_json```
```