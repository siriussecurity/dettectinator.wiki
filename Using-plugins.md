# Create your own plugins
Dettectinator comes with a rich set of plugins for common detection systems, but you can easily add new ones to accomodate your own flow.
Dettectinator scans the `./plugins` folder for modules containing data import plugins. The class name of the plugin has to be unique within Dettectinator.

## Detections
To create your own Detection plugins create a Python module in the `./plugins` folder and a class like the example below:
```python
from plugins.technique_import import TechniqueBase
from argparse import ArgumentParser
from collections.abc import Iterable


class TechniqueCustom(TechniqueBase):
    """
    Demo data import plugin
    """

    def __init__(self, parameters: dict) -> None:
        super().__init__(parameters)
        if 'dummy' not in self._parameters:
            raise Exception('ImportCustom: "dummy" parameter is required.')

    @staticmethod
    def set_plugin_params(parser: ArgumentParser) -> None:
        """
        Set command line arguments specific for the plugin
        :param parser: Argument parser
        """
        TechniqueBase.set_plugin_params(parser)

        parser.add_argument('--dummy', help='Dummy parameter', required=True)

    def get_data_from_source(self) -> Iterable:
        """
        Gets the use-case/technique data from the source.
        :return: Iterable, yields technique, detection
        """
        detections = {'T1055': 'Test', 'T1236': 'Another test'}

        for technique, detection in detections.items():
            detection = self._parameters["dummy"] + ": " + detection
            yield technique, detection
```

The custom data import plugin needs to derive from `TechniqueBase` and the name has to start with `Technique`. There are 2 methods that need to be implemented:

`set_plugin_params`: Call the function in the base class to add the default arguments. Then add arguments like in the example above, you can add as many as you need. When an argument is mandatory set the `required` argument to `True`. Validate if the required arguments are present in the `__init__` method like in the example above.

`get_data_from_source`: Use this function to get the data from the source. The function is defined as an Iterable, yield every techique/
detection combination from the source.

You can load the plugin by specifying the class name after the `-p` argument on the commandline.

## Datasources
To create your own Detection plugins create a Python module in the `./plugins` folder and a class like the example below:
```python
class DatasourceCustom(DatasourceBase):
    """
    Demo data import plugin
    """

    def __init__(self, parameters: dict) -> None:
        super().__init__(parameters)
        
        if 'dummy' not in self._parameters:
            raise Exception('ImportCustom: "dummy" parameter is required.')

    @staticmethod
    def set_plugin_params(parser: ArgumentParser) -> None:
        """
        Set command line arguments specific for the plugin
        :param parser: Argument parser
        """
        parser.add_argument('--dummy', help='Dummy parameter', required=True)

    def get_data_from_source(self) -> Iterable:
        """
        Gets the datasource/product data from the source.
        :return: Iterable, yields datasource, product
        """
        datasources = {'Active Directory Object Access': 'Test', 
                       'File Access': 'Another test'}

        for datasource, product in datasources.items():
            product = self._parameters["dummy"] + ": " + detection
            yield datasource, product
```

# Plugins that use Azure AD for authentication.
Plugins that use an API that require an Azure AD access token need a corresponding "App Registration/Service Principal" in Azure AD.
The App Registration needs API permissions to function. These permissions can be either "delegated" (user identity) or
"application" (service principal identity). The following permissions need to be specified:

| Plugin                    | delegated                                                | application                                                  |
|---------------------------|----------------------------------------------------------|--------------------------------------------------------------|
| ImportDefenderAlerts      | AdvancedHunting.Read (Microsoft Threat Protection)       | AdvancedHunting.Read.All (Microsoft Threat Protection)       |
| ImportDefenderCustomRules | CustomDetections.ReadWrite (Microsoft Threat Protection) | CustomDetections.ReadWrite.All (Microsoft Threat Protection) |
| ImportSentinelAlertRules  | user_impersonation (Azure Service Management)            | N/a                                                          |

When using delegeted permissions enable "Allow public client flows" under Authentication for the App Registration.

When the "secret" argument is used for the plugin on de command line, dettectinator will use the "application" permissions. If ommited the user will be asked
to perform an interactive logon and the "delegated" permissions will be used.

For some background on the API's see:
* https://learn.microsoft.com/en-us/microsoft-365/security/defender/api-access?view=o365-worldwide
* https://learn.microsoft.com/en-us/rest/api/securityinsights/stable/alert-rules/list?tabs=HTTP