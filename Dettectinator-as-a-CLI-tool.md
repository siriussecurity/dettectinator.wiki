You can use the command line tool to generate DeTT&CT techniques administration YAML files based on detections including their ATT&CK mapping from your SIEM / EDR. We have multiple plugins available that get this information from an API, file or other source. We call that data import plugins.

These data import plugins adds detections in the location field of a detection object for a specific ATT&CK technique (taking the applicable_to value into account). A default detection score of "1" is used for new techniques. When a technique was already present in a given YAML file, the score will be preserved, and a score logbook entry will be added with a "TODO" to let you know to review the score.

To run the CLI tool you need to install the required libraries first:
```commandline
pip install -r requirements.txt
```

The command line tool requires a data import plugin parameter to be specified. To get a list of available plugins run dettectinator.py without any argument:

```commandline
python dettectinator.py 
Please specify a valid data import plugin using the "-p" argument:
 - DatasourceDefenderEndpoints
 - DatasourceWindowsSecurityAuditing
 - DatasourceWindowsSysmon
 - TechniqueCsv
 - TechniqueDefenderAlerts
 - TechniqueDefenderIdentityRules
 - TechniqueElasticSecurityRules
 - TechniqueExcel
 - TechniqueSentinelAlertRules
 - TechniqueSigmaRules
 - TechniqueSplunkConfigSearches
 - TechniqueSuricataRules
 - TechniqueSuricataRulesSummarized
 - TechniqueTaniumSignals
```

Select a data import plugin and specify it using the `-p` argument. To see a list of all parameters add the `-h` argument, for example:

```
python dettectinator.py -p TechniqueTaniumSignals -h
Plugin "TechniqueTaniumSignals" has been found.
usage: dettectinator.py [-h] [-c CONFIG] -p PLUGIN -a APPLICABLE_TO [-d {enterprise,ics,mobile}] [-i INPUT_FILE] [-o OUTPUT_FILE] [-n NAME] [-ri RE_INCLUDE] [-re RE_EXCLUDE]
                        [-s STIX_LOCATION] [-ch] [-cl] [-l LOCATION_PREFIX] --host HOST --user USER --password PASSWORD [--search_prefix SEARCH_PREFIX]

optional arguments:
  -h, --help            show this help message and exit
  -c CONFIG, --config CONFIG
                        Configuration file location.
  -d {enterprise,ics,mobile}, --domain {enterprise,ics,mobile}
                        The ATT&CK domain (default = enterprise). This argument is ignored if a domain is specified in the YAML file.
  -i INPUT_FILE, --input_file INPUT_FILE
                        YAML filename for input.
  -o OUTPUT_FILE, --output_file OUTPUT_FILE
                        YAML filename for output.
  -n NAME, --name NAME  Value for the name attribute in the YAML file.
  -ri RE_INCLUDE, --re_include RE_INCLUDE
                        Regex for detection names that should be included.
  -re RE_EXCLUDE, --re_exclude RE_EXCLUDE
                        Regex for detection names that should be excluded.
  -s STIX_LOCATION, --stix_location STIX_LOCATION
                        Local STIX repository location.
  -ch, --check_unused   Check unused detections.
  -cl, --clean_unused   Clean unused detections.

required arguments:
  -p PLUGIN, --plugin PLUGIN
                        Data import plugin name.
  -a APPLICABLE_TO, --applicable_to APPLICABLE_TO
                        Systems that the detections are applicable to (comma seperated list).

TechniqueTaniumSignals:
  -l LOCATION_PREFIX, --location_prefix LOCATION_PREFIX
                        Location of the detection, will be prepended to the detection name.
  --host HOST           Tanium host
  --user USER           Tanium API username
  --password PASSWORD   Tanium API password
  --search_prefix SEARCH_PREFIX
                        Search prefix
(venv3) martijn@ubuntu:~/PycharmProjects/dettectinator/dettectinator$ python dettectinator.py -p TechniqueTaniumSignals -h
Plugin "TechniqueTaniumSignals" has been found.
usage: dettectinator.py [-h] [-c CONFIG] -p PLUGIN -a APPLICABLE_TO [-d {enterprise,ics,mobile}] [-i INPUT_FILE] [-o OUTPUT_FILE] [-n NAME] [-s STIX_LOCATION] [-ch] [-cl]
                        [-ri RE_INCLUDE] [-re RE_EXCLUDE] [-l LOCATION_PREFIX] --host HOST --user USER --password PASSWORD [--search_prefix SEARCH_PREFIX]

optional arguments:
  -h, --help            show this help message and exit
  -c CONFIG, --config CONFIG
                        Configuration file location.
  -d {enterprise,ics,mobile}, --domain {enterprise,ics,mobile}
                        The ATT&CK domain (default = enterprise). This argument is ignored if a domain is specified in the YAML file.
  -i INPUT_FILE, --input_file INPUT_FILE
                        YAML filename for input.
  -o OUTPUT_FILE, --output_file OUTPUT_FILE
                        YAML filename for output.
  -n NAME, --name NAME  Value for the name attribute in the YAML file.
  -s STIX_LOCATION, --stix_location STIX_LOCATION
                        Local STIX repository location.
  -ch, --check_unused   Check unused detections.
  -cl, --clean_unused   Clean unused detections.

required arguments:
  -p PLUGIN, --plugin PLUGIN
                        Data import plugin name.
  -a APPLICABLE_TO, --applicable_to APPLICABLE_TO
                        Systems that the detections are applicable to (comma seperated list).

TechniqueTaniumSignals:
  -ri RE_INCLUDE, --re_include RE_INCLUDE
                        Regex for detection names that should be included.
  -re RE_EXCLUDE, --re_exclude RE_EXCLUDE
                        Regex for detection names that should be excluded.
  -l LOCATION_PREFIX, --location_prefix LOCATION_PREFIX
                        Location of the detection, will be prepended to the detection name.
  --host HOST           Tanium host
  --user USER           Tanium API username
  --password PASSWORD   Tanium API password
  --search_prefix SEARCH_PREFIX
                        Search prefix

```

The command line tool has default arguments and arguments that are data import plugin specific. The default arguments are described below, the arguments for the plugins are described here (TODO).

#### Configuration file location: `-c`, `--config`
You can optionally supply the location of a configuration file. All Dettectinator and data import plugin arguments can also be supplied in this configuration file. The config file is in JSON format, all arguments need to be defined in their 'long' format, for example:

```json
{
  "plugin":  "ImportCsv",
  "applicable_to": "Windows servers, Windows desktops",
  "check_unused": 1,
  "file": "../examples/import.csv"
}
```
Any argument supplied on the command line will overrule the value supplied in the config file.

#### Data import plugin name (required): `-p`, `--plugin`

Dettectinator can import data from several data sources by supplying a plugin name. To get a list of all available plugins, run dettectinator.py without any arguments.

#### Systems that the detections or data sources are applicable to (required): `-a`, `--applicable_to`

You can specify a comma separated list of types of systems that the imported detections are applicable to. For instance "Windows servers, Linux servers, Windows desktops" etc.

#### The ATT&CK domain: `-d {enterprise,ics,mobile}`, `--domain {enterprise,ics,mobile}`

You can optionally specify the ATT&CK domain: enterprise, ics or mobile. By default it will use enterprise. This argument is ignored if a domain is specified in the input YAML file.

#### YAML filename for input: `-i`, `--input_file`

You can optionally specify an input YAML file that will be updated with the imported data. If no file name is specified an empty file will be used.

#### YAML filename for output: `-o`, `--output_file`

You can optionally specify an output YAML file. If no file name is specified the results will be written to the input file. If an input file name also hasn't been specified a default name will be generated for the output file.

#### Name attribute in YAML: `-n`, `--name`

You can specify a value for the name attribute in the YAML file. If no value is specified, the existing value will be preserverd and for new files the value "new" will be used.

#### Local STIX repository location: `-s`, `--stix_location`

You can optionally specify a location for a local STIX repository containing the MITRE ATT&CK STIX objects. Dettectinator uses this repository to generate the YAML files. This repository can be cloned from here: https://github.com/mitre/cti. Set the argument to the location of the cloned repository to use it. If no location is specified, an attempt will be made to download the information via MITRE's TAXII server.

#### Check/Clean unused detections: `-ch`, `--check_unused`, `-cl`, `--clean_unused`

When updating an existing YAML file you can choose to annotate or remove detections that are not present in the newly imported set of detections.