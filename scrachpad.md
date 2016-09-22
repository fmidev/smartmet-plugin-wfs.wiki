<h4>3.2.2 Query handler: Aviation observation data</h4>

This query handler is used for fetching the aviation observation data. The  data is returned in the IWXXM (ICAO Meteorological Information Exchange Model) format.
The following table contains the attributes used on the top level of the query configuration file. 


<b>Top level configuration parameters</b>

|Name  | Type | Description |
|------|------|--------------|
|constructor_name|string|The name of the stored query factory that is used in order to create the stored query handler  object. The expected value is "wfs_stored_aviation_observation_handler_factory".|


The following table contains attributes used inside the  _HandlerParam_ structure.

<b>HandlerParam structure</b>

|Name  | Type | Description |
|------|------|--------------|
|**Requested time interval** |||
|beginTime| time|The start time of the requested time period.|
|endTime| time|The end time of the requested time period.|
|maxHours| integer|The maximum permitted time interval expressed in hours. The default value is 168 hours (7 days). This attribute is not valid, if the "storedQueryRestrictions" attribute is set to "false" in the WFS Plugin configuration file.|
|**Requested geographical location/ area**|||
|places|string[]|The geographical location(s) expressed by an array of location names.|
|latlons|double[]|The geographical location(s) expressed by an array of latitude-longitude pairs.|
|geoids|integer[]|The geographical location(s) expressed by an array of geoids. |
|wmos|integer[]|An array of observation station WMO identifiers.|
|fmisids|integer[]|An array of observation station FMISID identifiers.|
|icaoCode|string[]|An array of ICAO identifiers. The ICAO identifier is a four-character alphanumeric code designating each airport around the world.|
|keyword|string[]|The geographical location(s) expressed by an array of keywords.|
|keyword_overwritable|boolean|The default values listen in the "keyword" parameter can be overwritten by using the location related input parameters only if the value of this parameter is "true".|
|boundingBox|double[]|The geographical location / area expressed by the bounding box coordinates. |
|maxDistance|double|The maximum search distance of the observation stations from the given geographical  location(s).|
|**Requested data** |||
|returnOnlyLatest|boolean|The attribute indicates weather to return only the latest values from the stations or all.|

|meteoParameters| string[]|An array of fields which values should be returned in the response.|
|crs| string|Specifies the coordinate projection. For example crs = "${crs:EPSG::4326}" maps to request parameter crs with the default value EPSG::4326.|
|timeZone| string|The time zone used in the response.|