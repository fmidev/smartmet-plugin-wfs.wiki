Notice that the query handlers do not usually use the WFS request parameters directly when executing  a query. The WFS request parameters must be first mapped to the stored query parameters defined in the _HandlerParam_ structure. So, instead of using directly the WFS request parameters the stored query handler uses the parameters defined in the _HandlerParam_ structure.

<b>Named parameters </b>
The named parameters can be seen as internal parameters that can be used in the same way in the configuration file as the WFS request parameters  when the parameters are mapped to the actual stored query parameters. The named parameters are defined with the "named_params"  attribute which contains an array of the _NamedParam_ structures. A typical named parameter definition contains just the name of the parameter and its value definition.

The _NamedParam_ structure contains the following attributes:

<b>Named parameter structure </b>

|Name | Type | Description |
|-----|------|-------------|
|name |string |The name of the parameter.|
|def |scalar config value  or an array of such values |The definition of the value of scalar parameter or of array parameter items. |
|min_size |integer |The lower permitted size of the array. The default value is "0".|
|max_size |integer |The upper permitted size of the array.|
|allow_optional |boolean |This attribute specifies whether the parameter is optional.|
|register |boolean |This attribute specifies whether the parameter is registered as a query handler parameter (which are usually defined in the _HandlerParam_ structure). Current implementation registers it as a string parameter and it is required to map to query string parameters if such mapping is being used. No other types are currently supported. The default value is "false".|







