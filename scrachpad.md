<h3>3.2 Query handlers</h3>

The WFS plugin contains several query handlers that are used to fetch the  query data. We have to use the appropriate query handler based to on the data to be fetched. For example, there is a query handler that is used for querying observation data. This query handler cannot be used for querying forecast data and we have to use another query handler for this purpose. So we have query handlers that are used for different purposes and these query handlers use different query parameters.

The "constructor_name" attribute is used  to define the symbolic name for the "factory" object that is responsible for creating the actual query handler object. The WFS plugin contains the following query handler factories.

<b> Query handler factories </b>

|Factory name | Query data |
|-------------|------------|
|wfs_obs_handler_factory |Observation data.|
|wfs_flash_handler_factory|Lightning observation data.|
|wfs_stored_aviation_observation_handler_factory|Aviation observation data.|
|wfs_stored_mast_handler_factory |Multi-sensor observation data.|
|wfs_stored_air_nuclide_handler_factory|Air radionuclide activity concentration data.|
|wfs_forecast_handler_factory|Forecast data.|
|wfs_stored_qe_download_handler_factory| |Forecast data downloading (the data source is QEngine).|
|wfs_stored_file handler_handler_factory| |Forecast data downloading (the data source is query files).|
|wfs_stored_grid_handler_factory| |Forecast data in grid format.|
|wfs_winterweather_probabilities_query_handler_factory| |Forecast data for different winter weather conditions.|
|wfs_isoline_query_handler_factory| |Forecast parameter values of the given area returned as GML isolines.|
|wfs_coverage_query_handler_factory| |Forecast parameter values of the given area returned as GML isobars.|
|wfs_winterweather_coverage_query_handler_factory| |Forecast for winter weather conditions of the given area returned as GML isobars.|
|wfs_stored_geoserver_handler_factory| |Geographical data downloading.|
|wfs_get_data_set_by_id_handler_factory| |Predefined data sets.|
|wfs_get_feature_by_id_handler_factory| |The mandatory implementation of the "GetFeatureById" stored query defined in the WFS 2.0 standard.|


