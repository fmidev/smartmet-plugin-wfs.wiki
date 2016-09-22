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
<tr><td "colspan=3>Requested time period</td></tr>
|beginTime| time|The start time of the requested time period.|
|endTime| time|The end time of the requested time period.|
|timeStep| integer|The time interval between the requested observations expressed in minutes.|
|hours| integer[]|The requested times expressed in the list of hours (for example “12,13,18,19”).|
|weekDays| integer[]|The requested times expressed in the list of weekdays.|
|Requested geographical location / area|