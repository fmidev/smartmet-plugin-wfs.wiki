<h4>3.2.1 Query handler : Observation data</h4>

This query handler is responsible for queries that are used to fetch the meteorological observation data from the ObsEngine module. The observation data is usually fetched over the given time interval from the given geographical area or from the given observation stations. 

The following table contains attributes used on the top level of the query configuration file. 
<b>Top level configuration parameters</b>

|Name  | Type | Description |
|------|------|--------------|
|constructor_name|string|The value of this attribute must be "wfs_obs_handler_factory".|
|maxHours|double|The maximum allowed length of the requested time interval expressed in hours. The default value is "168" (7 days). This parameter is not valid, if the "storedQueryRestrictions" parameter is set to "false" in the WFS Plugin configuration file.|
|maxStationCount|integer|The maximum allowed number of the requested observation stations. This number is currently checked for bounding boxes only. The "ProcessingError" exception report is returned if the actual count exceeds the given limit. The default value "0" means unlimited. The default value is also used, if the "storedQueryRestrictions" parameter is set to "false" in the WFS Plugin configuration file.|
|separateGroups|boolean|The parameter defines weather the returned observation records should be grouped (in the XML response) by the observation stations. The default value is "false".|
|supportQCParameters|boolean|The parameters defines weather the query handler should allow "qc_" prefixed name in the "meteoParameters" array.|

The following table contains attributes used inside the  _HandlerParam_ structure.

<b>HandlerParam structure</b>

|Name  | Type | Description |
|------|------|--------------|
|**Requested time period** |||
|beginTime| time|The start time of the requested time period.|
|endTime| time|The end time of the requested time period.|
|timeStep| integer|The time interval between the requested observations expressed in minutes.|
|hours| integer[]|The requested times expressed in the list of hours (for example “12,13,18,19”).|
|weekDays| integer[]|The requested times expressed in the list of weekdays.|
|**Requested geographical location / area**|||
|places| string[]|The geographical location(s) expressed by an array of location names.|
|latlons| double[]|The geographical location(s) expressed by an array of latitude-longitude pairs.|
|geoids| integer[]|The geographical location(s) expressed by an array of geoids. |
|wmos| integer[]|An array of observation station WMO identifiers.|
|fmisids| integer[]|An array of observation station FMISID identifiers.|
|keyword| string[]|The geographical location(s) expressed by an array of keywords.|
|keyword_overwritable| boolean|The default values listen in the "keyword" parameter can be overwritten by using the location related input parameters only if the value of this parameter is "true".|
|boundingBox| double[]|The geographical location / area expressed by the bounding box coordinates. |
|maxDistance| double|The maximum search distance of the observation stations from the given geographical  location(s).|
|lpnns| integer[]|An array of observation station LPNN identifiers.|
|stationType| string|The type of the observation station (defined in the ObsEngine configuration).|
|numOfStations| integer|The maximum number of the observation stations returned around the given geographical location (inside the radius of "maxDistance"). |
|**Requested data **|||
|meteoParameters| string[]|An array of fields which values should be returned in the response.|
|crs| string|The coordinate projection used in the response.|
|timeZone| string|The time zone used in the response.|
|locale| string|The value of the "Locale" (for example fi_FI.utf8). |
|precision| integer|The precision (= number of decimals) of the requested numeric fields.|
|missingValue| double|The value that is returned when the value of the requested numeric field is missing.|
|missingText| string|The value that is returned when the value of the requested field is missing.|
|maxEpochs| integer|The maximum number of time epochs that can be returned. If the estimated number before query is larger than the specified one then the query is aborted. This parameter is not valid if the "storedQueryRestrictions" parameter is set to "false" in the WFS Plugin configuration file.|
|qualityInfo| string|The quality code information of the measured values will be included into the response if the parameter value is "on".|
