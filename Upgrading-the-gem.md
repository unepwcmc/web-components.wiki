### 1.1.0 from prior versions

**Incomplete: please add more if you find them**

- add ```//= link wcmc_components_manifest.js``` to the config/manifest.json
- change ```table_attr``` to ```table_attribute```
- change ```Tool.attributes_to_json('filters')``` to ```Tool.table_filters_with_options.to_json```
- change ```Tool.attributes_to_json('legends')``` to ```Tool.table_legends_with_options.to_json```
- add ```//= link wcmc_components_manifest.js``` to the config/manifest.json
- add ```add_form_methods_for_associated_records``` to filterable classes if they should be editable
- if you want the record show pages to be in a modal, add this to the filterable class: 
```
def table_show_path
  nil
end
```