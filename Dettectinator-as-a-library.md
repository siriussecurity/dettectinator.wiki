Install the Python library with `pip install dettectinator` and include one of the classes underneath to your python code. With these classes you are able to programmatically edit DeTT&CT YAML files. It supports creating data source, techniques and groups administration YAML files.

For data sources and techniques it also support the mutation of existing files. For these files mutations are annotated in the comment fields (for detections in the score logbook). You can instantiate these classes with a reference to your YAML file or leave it blank to create a new YAML file.

- DettectDataSourcesAdministration
- DettectTechniquesAdministration
- DettectGroupsAdministration

Import these classes to use them in your custom application, for example:

`from dettectinator import DettectDataSourcesAdministration`

You can optionally specify the `local_stix_path` parameter that refers to a location of a local STIX repository containing the MITRE ATT&CK STIX objects. Dettectinator uses this repository to generate the YAML files. This repository can be cloned from here: https://github.com/mitre/cti. If you don't specify a `local_stix_path` parameter, an attempt will be made to download the information via MITRE's TAXII server.

**DettectDataSourcesAdministration**

```python
# Open an existing YAML file:
dettect_ds = DettectDataSourcesAdministration('data_sources.yaml')

# Or create a new YAML file:
dettect_ds = DettectDataSourcesAdministration()

# Determine your data sources somewhere/somehow in your code and put them in a dictionary.
# data_quality is optional. When omitted default scores of 1 will be used for all data quality dimensions.
# For example like this:
data_sources = {}
data_sources['Process Creation']    = [{'applicable_to': ['all'],
                                        'products': ['Windows Event Log'],
                                        'available_for_data_analytics': True,
                                        'data_quality': { 'device_completeness': 5,
                                                          'data_field_completeness': 5,
                                                          'timeliness': 5,
                                                          'consistency': 5,
                                                          'retention': 5}
                                       },
                                       {'applicable_to': ['laptops'],
                                       'products': ['Sysmon'],
                                       'available_for_data_analytics': True}]
data_sources['Command Execution']   = [{'applicable_to': ['servers'],
                                        'products': ['Sysmon'],
                                        'available_for_data_analytics': True}]
data_sources['Process Termination'] = [{'applicable_to': ['all'],
                                        'products': ['Sysmon'],
                                        'available_for_data_analytics': True}]
data_sources['Drive Creation']      = [{'applicable_to': ['workstations'],
                                        'products': ['Windows Event Log'],
                                        'available_for_data_analytics': True}]

# Update the YAML file with the given data sources:
# - check_unused_data_sources: Warn on data sources that are not present in the imported set of data sources.
# - clean_unused_data_sources Clean data sources that are not present in the imported set of data sources.
warnings, results = dettect_ds.update_data_sources(data_sources, check_unused_data_sources=True, clean_unused_data_sources=True)

# Optionally set a name to be used in the YAML file:
dettect_ds.set_name('My Organization')

# Save the YAML file. Leave filename empty to overwrite the loaded YAML file.
dettect_ds.save_yaml_file('data_sources_updated.yaml')
```

**DettectTechniquesAdministration**

```python
# Open an existing YAML file:
dettect = DettectTechniquesAdministration('techniques.yaml')

# Or create a new YAML file:
dettect = DettectTechniquesAdministration()

# Determine your detections somewhere/somehow in your code and put them in a dictionary. For example like this:
rules = {}
rules['Detection A'] = {'applicable_to': ['all'],                       'location_prefix': 'Splunk', 'techniques': ['T1055']}
rules['Detection B'] = {'applicable_to': ['all'],                       'location_prefix': 'Splunk', 'techniques': ['T1529']}
rules['Detection C'] = {'applicable_to': ['Windows 3.1'],               'location_prefix': 'Splunk', 'techniques': ['T1055']}
rules['Detection D'] = {'applicable_to': ['Windows 3.1', 'Windows 97'], 'location_prefix': 'EDR',    'techniques': ['T1055']}
rules['Detection E'] = {'applicable_to': ['Windows 3.1', 'Windows 97'], 'location_prefix': 'EDR',    'techniques': ['T1561']}
rules['Detection F'] = {'applicable_to': ['Windows 3.1', 'Windows 97'], 'location_prefix': 'EDR',    'techniques': ['T1561']}
rules['Detection G'] = {'applicable_to': ['all'],                       'location_prefix': 'EDR',    'techniques': ['T1561']}

# Update the YAML file with the given detections.
# - check_unused_detections: Warn on detections that are not present in the imported set of detections.
# - clean_unused_detections: Clean detections that are not present in the imported set of detections.
# - location_prefix_unused_detections: Only check unused detections with this location prefix.
# - check_unused_applicable_to: Warn on applicable_to values that are not present in the imported set of detections.
# - clean_unused_applicable_to: Clear applicable_to values that are not present in the imported set of detections.
warnings, results = dettect.update_detections(rules, check_unused_detections=True, clean_unused_detections=True, location_prefix_unused_detections='', check_unused_applicable_to=False, clean_unused_applicable_to=False)

# Optionally set a name to be used in the YAML file:
dettect_ds.set_name('My Organization')

# Save the YAML file. Leave filename empty to overwrite the loaded YAML file.
dettect.save_yaml_file('techniques_updated.yaml')
```
**DettectGroupsAdministration**

```python
# Testing groups YAML:
dettect = DettectGroupsAdministration(local_stix_path=local_stix_path)

groups = {}
groups['APT1'] = {'campaign': 'P0wn them all', 'techniques': ['T1566.002', 'T1059.001', 'T1053.005'],
                  'software': ['S0002']}
groups['APT2'] = {'campaign': 'Sneaky H4x0rs', 'techniques': ['T1055', 'T1561', 'T9999'],
                  'software': ['S0012']}

warnings, results = dettect.add_groups(groups)

output = warnings + results
if len(output) > 0:
    print('\nPlease review the following items:')
    print(' - ' + '\n - '.join(output))
dettect.save_yaml_file('groups.yaml')
```