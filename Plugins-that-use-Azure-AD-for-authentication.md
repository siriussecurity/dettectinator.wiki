Plugins that use an API that require an Azure AD access token need a corresponding "App Registration/Service Principal" in Azure AD.
The App Registration needs API permissions to function. These permissions can be either "delegated" (user identity) or
"application" (service principal identity). The following permissions need to be specified:

| Plugin                    | delegated                                                | application                                                  |
|---------------------------|----------------------------------------------------------|--------------------------------------------------------------|
| ImportDefenderAlerts      | AdvancedHunting.Read (Microsoft Threat Protection)       | AdvancedHunting.Read.All (Microsoft Threat Protection)       |
| ImportDefenderCustomRules | CustomDetections.ReadWrite (Microsoft Threat Protection) | CustomDetections.ReadWrite.All (Microsoft Threat Protection) |
| ImportSentinelAlertRules  | user_impersonation (Azure Service Management)            | N/a                                                          |

When using delegeted permissions enable "Allow public client flows" under Authentication for the App Registration.

When the "secret" argument is used for the plugin on de command line or provided in a [JSON config file](Dettectinator-as-a-CLI-tool#configuration-file-location--c---config), dettectinator will use the "application" permissions. If ommited the user will be asked
to perform an interactive logon and the "delegated" permissions will be used.

For some background on the API's see:
* https://learn.microsoft.com/en-us/microsoft-365/security/defender/api-access?view=o365-worldwide
* https://learn.microsoft.com/en-us/rest/api/securityinsights/stable/alert-rules/list?tabs=HTTP