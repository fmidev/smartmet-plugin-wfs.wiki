## WFS Plugin## 
The WFS plugin offers a convenient way to fetch the meteorological, climatological and geographical data  over the Web using the HTTP protocol. The WFS plugin fetches this data from the Smartmet Server engines such as  QEngine, ObsEngine, GeoEngine, etc. The data is delivered in the XML format. 

The WFS plugin meets the requirements of the <a href="http://inspire.ec.europa.eu/"> INSPIRE (Infrastructure for spatial information in the European Community)</a> compliant interfaces. The following links give the details of the INSPIRE workprogramme, the technical guidance and data specification of INSPIRE. <a href="http://inspire.ec.europa.eu/index.cfm/pageid/2/list/5">INSPIRE Workprogramme: Data Specifications</a>, <a href="http://inspire.ec.europa.eu/documents/Network_Services/Technical_Guidance_Download_Services_v3.1.pdf"> Technical Guidance for the implementation of INSPIRE Download Services</a> and <a href="http://inspire.ec.europa.eu/documents/Data_Specifications/INSPIRE_DataSpecification_AC-MF_v3.0.pdf"> Data Specification on Atmospheric Conditions and Meteorological Geographical Features–Technical Guidelines</a>

The WFS plugin implements the  <a href="http://docs.geoserver.org/latest/en/user/services/wfs/reference.html">Web Feature Service (WFS)</a>  interface specified by <a href="http://www.opengeospatial.org">Open Geospatial Consortium, Inc. </a>. This interface is described in detail in the  <a href="http://www.opengeospatial.org/standards/wfs">Web Feature Service interface</a>.  In this document we describe the basic usage and the configuration of the WFS service.

<h3> WFS Requests </h3>
The WFS interface standard defines the various kinds of requests the WFS plugin supports. The requests can be sent to the WFS interface in different ways.  

The simplest way to send a WFS request is to use an HTTP GET message so that all necessary parameters can be given in the URL. In the WFS standard this type of request is called as a KVP request (keyword-value pair).

Another way to send a request is to use an HTTP POST message so that the actual WFS request is delivered in XML format in the content part of the HTTP message. In this document we use only KVP requests.
The WFS interface can support the following requests: 
* GetCapabilities (discovery operation)
* ListStoredQueries (stored query operation)
* DescribeStoredQueries (stored query operation)
* DescribeFeatureType (discovery operation)
* GetPropertyValue (query operation)
* GetFeature (query operation)
* yGetFeatureWithLock (query & locking operation)
* LockFeature (locking operation)
* Transaction (transaction operation)
* CreateStoredQuery (stored query operation)
* DropStoredQuery (stored query operation)

FMI implementation of WFS plugin  does not support all these requests.  Using the GetCapabilities request we can find out the requests that are supported by the current WFS implementation.
<pre><code>http://data.fmi.fi/wfs?request=GetCapabilities </code></pre>
The GetCapabilities request returns a lot of information about the capabilities of the current WFS implementation. The WFS interface standard document provides  more information about the  response to this request.

<h3>Usage</h3>
In this section we explain the basic steps needed to use the WFS interface.
FMI WFS is specially designed for the stored queries so that  large data sets can be treated effectively.

The basic steps needed to use the WFS interface are 1) find out the available stored queries 2) find out the parameters the stored query supports and 3) request the query data. We will elaborate these steps below.

<h4> Step 1: Find out the available stored queries :</h4>
Using the "ListStoredQueries" request, we can  find out the available stored queries in the current WFS interface. <pre><code> http://data.fmi.fi/wfs?request=ListStoredQueries </code></pre>

The response contains a list of available queries and links to the XML schemas related to these queries:
````
<?xml version="1.0" encoding="UTF-8"?>
	<ListStoredQueriesResponse xmlns="http://www.opengis.net/wfs/2.0"
  		xmlns:inspire_common="http://inspire.ec.europa.eu/schemas/common/1.0"
  		xmlns:ef="http://inspire.ec.europa.eu/schemas/ef/3.0"
  		xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  		xsi:schemaLocation="http://www.opengis.net/wfs/2.0 http://schemas.opengis.net/wfs/2.0/wfs.xsd
  		http://inspire.ec.europa.eu/schemas/common/1.0 http://inspire.ec.europa.eu/schemas/common/1.0/common.xsd
  		http://inspire.ec.europa.eu/schemas/ef/3.0 http://inspire.ec.europa.eu/schemas/ef/3.0/EnvironmentalMonitoringFacilities.xsd">

  		<StoredQuery id="fmi::forecast::ecmwf::surface::coverage::temperature">
    			<Title>Weather parameter coverage as GML-contours</Title>
    			<ReturnFeatureType xmlns:wfstype="http://inspire.ec.europa.eu/schemas/omso/3.0"  							xsi:schemaLocation="http://inspire.ec.europa.eu/schemas/omso/3.0 								http://inspire.ec.europa.eu/schemas/omso/3.0/SpecialisedObservations.xsd">wfstype:GridSeriesObservation
			</ReturnFeatureType>
  		</StoredQuery>

  		<StoredQuery id="fmi::forecast::ecmwf::surface::coverage::wind">
    			<Title>Weather parameter coverage as GML-contours</Title>
    				<ReturnFeatureType xmlns:wfstype="http://inspire.ec.europa.eu/schemas/omso/3.0"  								xsi:schemaLocation="http://inspire.ec.europa.eu/schemas/omso/3.0 								http://inspire.ec.europa.eu/schemas/omso/3.0/SpecialisedObservations.xsd">wfstype:GridSeriesObservation
				</ReturnFeatureType>
  		</StoredQuery>

  		<StoredQuery id="fmi::forecast::ecmwf::surface::isoline::pressure">
    			<Title>Pressure isolines as GML-contours</Title>
    			<ReturnFeatureType xmlns:wfstype="http://inspire.ec.europa.eu/schemas/omso/3.0"  							xsi:schemaLocation="http://inspire.ec.europa.eu/schemas/omso/3.0 								http://inspire.ec.europa.eu/schemas/omso/3.0/SpecialisedObservations.xsd">wfstype:GridSeriesObservation
			</ReturnFeatureType>
  		</StoredQuery>

  		<StoredQuery id="fmi::forecast::ecmwf::surface::point::multipointcoverage">
    			<Title>ECMWF Point Weather Forecast</Title>
    			<ReturnFeatureType xmlns:wfstype="http://inspire.ec.europa.eu/schemas/omso/3.0"  							xsi:schemaLocation="http://inspire.ec.europa.eu/schemas/omso/3.0 								http://inspire.ec.europa.eu/schemas/omso/3.0/SpecialisedObservations.xsd">wfstype:GridSeriesObservation
			</ReturnFeatureType>
  			</StoredQuery>

  		<StoredQuery id="fmi::forecast::ecmwf::surface::point::timevaluepair">
    			<Title>ECMWF Point Weather Forecast</Title>
    			<ReturnFeatureType xmlns:wfstype="http://inspire.ec.europa.eu/schemas/omso/3.0"  							xsi:schemaLocation="http://inspire.ec.europa.eu/schemas/omso/3.0 								http://inspire.ec.europa.eu/schemas/omso/3.0/SpecialisedObservations.xsd">wfstype:PointTimeSeriesObservation
			</ReturnFeatureType>
  		</StoredQuery>
````