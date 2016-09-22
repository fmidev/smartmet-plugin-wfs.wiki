<h4>3.2.2 Query handler : Lightning observation data</h4>

This query handler is used to  fetch the  lightning observation data.
The following table contains attributes used on the top level of the query configuration file.

<b>Top level configuration parameters</b>

|Name  | Type | Description |
|------|------|--------------|
|constructor_name|string|The name of the stored query factory that is used in order to create the stored query handler  object. The expected value is "wfs_flash_handler_factory".|
|stationType| string|The observation station type. The default value is "flash".|
|maxHours| integer|The maximum allowed length of the requested time interval expressed in hours. The default value is "168" (7 days). This parameter is not valid, if the "storedQueryRestrictions" parameter is set to "false" in the WFS Plugin configuration file.|
|missingText| string|The value that is returned when the value of the requested field is missing.|
|timeBlockSize| integer|The length of a time step used for counting lightning observations. The length. is expressed in seconds. Only time steps with full length are supported. This parameter is not valid, if the "storedQueryRestrictions" parameter is set to "false" in the WFS Plugin configuration file.|

The following table contains attributes used inside the  _HandlerParam_ structure.

<b>HandlerPrama structure</b>

|Name  | Type | Description |
|------|------|--------------|
|**Requested time interval** |||
|beginTime| time|The start time of the requested time period.|
|endTime| time|The end time of the requested time period.|
|**Requested geographical location/ area**|||
|boundingBox| double[]|The geographical location / area expressed by the bounding box coordinates.|
|**Requested time interval** |||
|meteoParameters| string[]|An array of fields which values should be returned in the response.|
|crs| string|Specifies the coordinate projection. For example crs = "${crs:EPSG::4326}" maps to request parameter crs with the default value EPSG::4326.|
|timeZone| string|The time zone used in the response.|