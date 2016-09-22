<h4>3.2.9 Query handler: Grid data</h4>

This query handler is responsible for queries that are used to fetch the forecast data in the grid format.


The following table contains the attributes used on the top level of the query configuration file. 


<b>Top level configuration parameters</b>

|Name  | Type | Description |
|------|------|--------------|
|constructor_name|string|The name of the stored query factory that is used in order to create the stored query handler  object. The expected value is "wfs_stored_grid_handler_factory".|


The  _HandlerParam_ structure contains the following parameters when using this query handler.

<b>HandlerParam structure</b>

|Name  | Type | Description |
|------|------|--------------|
|**Requested time period** |||
|beginTime|time|The start time of the requested time period (YYYY-MM-DDTHHMIZ).|
|endTime|time|The end time of the requested time period  (YYYY-MM-DDTHHMIZ).|
|timeStep|integer|The time interval between the requested records expressed in minutes.|
|timeSteps|integer|The number of the requested time steps (= number of data records).|
|startStep|integer|The index number of the first selected time step since the start time.|
|hours|integer[]|The requested times expressed in the list of hours HH (for example “12,13,18,19”).|
|times|integer[]|The requested times expressed in the list of hours and minutes HHMM (for example “1200,1230,1300,1330”).|
|**Requested geographical location / area**|||
|boundingBox|double[]|The geographical location / area expressed by the bounding box coordinates. |
|**Requested data** |||
|producer|string[]|An array of the data producer names.|
|originTime|time|The origin time of the weather models that should be used. This might be omitted in the query.|
|param|string[]|An array of fields which values should be returned in the response.|
|precision|integer|The precision (= number of decimals) of the requested numeric fields.|
|level|integer[]|An array of the model levels that can be used in the query. An empty array means that all the levels can be used.|
|levelType|string|The level type that can be used in the query.|
|scaleFactor|float|The scale factor for the returned data.|
|datastep|integer|The spatial data interval for output.|
|precision|integer|This attribute specifies the precision (= number of decimals) of the response data. |
|missingText|string|The value that is returned when the value of the requested field is missing.|
|dataCRS|string|The coordinate projection used in the response.|

