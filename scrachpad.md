<h4>Step 3:Request the query data </h4>
At this point we should know which stored queries are available and which parameters they support. Now we can fetch the actual query data by using the "GetFeature" request:
<pre><code>
http://data.fmi.fi/wfs?request=GetFeature&storedquery_id=fmi::forecast::ecmwf::surface::coverage::temperature	&bbox=21,66,22,6&starttime=2016-05-09T09:00:00Z&endtime=2016-05-09T09:00:00Z
</code></pre>
A typical response could be like the following:
<pre>
&lt;?xml version="1.0" encoding="UTF-8"?&gt;
&lt;wfs:FeatureCollection timeStamp="2016-05-12T06:50:57Z" numberMatched="2" numberReturned="2" xmlns:wfs="http://www.opengis.net/wfs/2.0" ... &gt;
&nbsp;&nbsp;&lt;!Hyphens One member per time and parameter type Hyphens&gt;
&nbsp;&nbsp;&lt;wfs:member&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;omso:GridSeriesObservation gml:id="wfs-member-1"&gt;				
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;om:phenomenonTime&gt;&lt;gml:TimeInstant gml:id="phenomenon-time-wfs-member-1"&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;gml:timePosition&gt;2016-05-09T09:00:00Z&lt;/gml:timePosition&gt; &lt;!-- Data time stamp --&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/gml:TimeInstant&gt;&lt;om:phenomenonTime&gt;     			&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;&lt;om:resultTime>&gt;&lt;!-- Model analysis time --&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;gml:TimeInstant gml:id="result-time-wfs-member-1"gt;&lt;gml:timePosition&gt;2016-05-12T06:50:57Z&lt;/gml:timePositiongt;&lt;/gml:TimeInstant&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/om:resultTime&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;om:procedure xlink:href="http://xml.fmi.fi/inspire/process/hirlam_painepinta"/&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;om:parameter&gt;
      					<om:NamedValue>
        						<om:name xlink:href="http://inspire.ec.europa.eu/codeList/ProcessParameterValue/value/numericalModel/analysisTime"/>
        						<om:value><gml:TimeInstant gml:id="analysis-time-wfs-member-1">
							<gml:timePosition>2016-05-11T12:00:00Z</gml:timePosition>
						</gml:TimeInstant></om:value>
      					</om:NamedValue>
    				</om:parameter>
    				<om:observedProperty xlink:href="http://127.0.0.1:8080/meta?observableProperty=forecast&amp;param=temperature"/>
    				<om:featureOfInterest>
      					<sams:SF_SpatialSamplingFeature gml:id="spatial-sampling-feature-wfs-member-1">
      						<sam:sampledFeature/> <!-- Sampling feature is actually a requested bbox -->
      						<sams:shape>
							<gml:Polygon gml:id="spatial-sampling-feature-requested-bounding-box-wfs-member-1">
        								<gml:exterior><gml:LinearRing><gml:coordinates>
									61.000000,21.000000 62.000000,21.000000 62.000000,22.000000 61.000000,22.000000 61.000000,21.000000
								</gml:coordinates></gml:LinearRing></gml:exterior>
      							</gml:Polygon>
    						</sams:shape>
  					</sams:SF_SpatialSamplingFeature>
				</om:featureOfInterest>
  				<om:result>
      					<fmicov:phenomenonArea dateTime="2016-05-09T09:00:00Z" parameter="Temperature" unit="C" low="1" high="9" srsDimension="2"
      						gml:id="fmicov-phenomenon-area-wfs-member-1-Temperature" srsName="http://www.opengis.net/def/crs/EPSG/0/4326">
						<gml:surfaceMember>
		  					<gml:Surface gml:id="fmicov-phenomenon-area-Temperature-wfs-member-1-surface-member-1">
	    							<gml:patches><gml:PolygonPatch> <!-- exterior ring -->
									<gml:exterior><gml:LinearRing><gml:coordinates>
										61.000000 21.000000,62.000000 21.000000,62.000000 21.224317,62.000000 
										21.224317,61.982857 21.238757,61.968421 21.255904,61.927957 21.283869,61.900000 
										21.332396,61.885965 21.341893,61.866667 21.355932,61.818391 21.374328,61.800000 
										21.413091,61.565714 21.421665,61.500000 21.455960,61.479775 21.376163,61.467857 
										21.355932,61.439175 21.316746,61.400000 21.298340,61.363158 21.292757,61.325000 
										21.191181,61.146154 21.155877,61.129268 21.126600,61.100000 21.109710,61.000000 
										21.110864,61.000000 21.000000
									</gml:coordinates></gml:LinearRing></gml:exterior>
	      							</gml:PolygonPatch></gml:patches>
	  						</gml:Surface>
						</gml:surfaceMember>
    					</fmicov:phenomenonArea>
				</om:result>
			</omso:GridSeriesObservation>
		</wfs:member>
	</wfs:FeatureCollection>

</pre>


<!DOCTYPE html>
<?xml version="1.0" encoding="UTF-8"?>
	<DescribeStoredQueriesResponse xmlns="http://www.opengis.net/wfs/2.0"
		 ...
		http://www.opengis.net/gml/3.2 http://schemas.opengis.net/gml/3.2.1/gml.xsd">

  		<StoredQueryDescription id="fmi::forecast::ecmwf::surface::coverage::temperature">
    			<Title>Weather parameter coverage as GML-contours</Title>
    			<Abstract>
    				Weather parameter forecast for an area returned in GML-contours. Contours are polygons. Area can be specified as bbox parameter.
    			</Abstract>
</StoredQueryDescription>

	</DescribeStoredQueriesResponse>
</html>

```
xml
<?xml version="1.0" encoding="UTF-8"?>
	<wfs:FeatureCollection timeStamp="2016-05-12T06:50:57Z" numberMatched="2" numberReturned="2" xmlns:wfs="http://www.opengis.net/wfs/2.0" ... >  
		<!-- One member per time and parameter type -->
    		<wfs:member>
      			<omso:GridSeriesObservation gml:id="wfs-member-1">				
				<om:phenomenonTime>	<gml:TimeInstant gml:id="phenomenon-time-wfs-member-1">
					<gml:timePosition>2016-05-09T09:00:00Z</gml:timePosition> <!-- Data time stamp -->
				</gml:TimeInstant></om:phenomenonTime>      				
      				<om:resultTime> <!-- Model analysis time -->
					<gml:TimeInstant gml:id="result-time-wfs-member-1"><gml:timePosition>2016-05-12T06:50:57Z</gml:timePosition></gml:TimeInstant>
    				</om:resultTime>
    				<om:procedure xlink:href="http://xml.fmi.fi/inspire/process/hirlam_painepinta"/>
    				<om:parameter>
      					<om:NamedValue>
        						<om:name xlink:href="http://inspire.ec.europa.eu/codeList/ProcessParameterValue/value/numericalModel/analysisTime"/>
        						<om:value><gml:TimeInstant gml:id="analysis-time-wfs-member-1">
							<gml:timePosition>2016-05-11T12:00:00Z</gml:timePosition></gml:exterior>
	      							</gml:PolygonPatch></gml:patches>
	  						</gml:Surface>
						</gml:surfaceMember>
    					</fmicov:phenomenonArea>
				</om:result>
			</omso:GridSeriesObservation>
		</wfs:member>
	</wfs:FeatureCollection>
						</gml:TimeInstant></om:value>
      					</om:NamedValue>
    				</om:parameter>
    				<om:observedProperty xlink:href="http://127.0.0.1:8080/meta?observableProperty=forecast&amp;param=temperature"/>
    				<om:featureOfInterest>
      					<sams:SF_SpatialSamplingFeature gml:id="spatial-sampling-feature-wfs-member-1">
      						<sam:sampledFeature/> <!-- Sampling feature is actually a requested bbox -->
      						<sams:shape>
							<gml:Polygon gml:id="spatial-sampling-feature-requested-bounding-box-wfs-member-1">
        								<gml:exterior><gml:LinearRing><gml:coordinates>
									61.000000,21.000000 62.000000,21.000000 62.000000,22.000000 61.000000,22.000000 61.000000,21.000000
								</gml:coordinates></gml:LinearRing></gml:exterior>
      							</gml:Polygon>
    						</sams:shape>
  					</sams:SF_SpatialSamplingFeature>
				</om:featureOfInterest>
  				<om:result>
      					<fmicov:phenomenonArea dateTime="2016-05-09T09:00:00Z" parameter="Temperature" unit="C" low="1" high="9" srsDimension="2"
      						gml:id="fmicov-phenomenon-area-wfs-member-1-Temperature" srsName="http://www.opengis.net/def/crs/EPSG/0/4326">
						<gml:surfaceMember>
		  					<gml:Surface gml:id="fmicov-phenomenon-area-Temperature-wfs-member-1-surface-member-1">
	    							<gml:patches><gml:PolygonPatch> <!-- exterior ring -->
									<gml:exterior><gml:LinearRing><gml:coordinates>
										61.000000 21.000000,62.000000 21.000000,62.000000 21.224317,62.000000 
										21.224317,61.982857 21.238757,61.968421 21.255904,61.927957 21.283869,61.900000 
										21.332396,61.885965 21.341893,61.866667 21.355932,61.818391 21.374328,61.800000 
										21.413091,61.565714 21.421665,61.500000 21.455960,61.479775 21.376163,61.467857 
										21.355932,61.439175 21.316746,61.400000 21.298340,61.363158 21.292757,61.325000 
										21.191181,61.146154 21.155877,61.129268 21.126600,61.100000 21.109710,61.000000 
										21.110864,61.000000 21.000000
									</gml:coordinates></gml:LinearRing></gml:exterior>
	      							</gml:PolygonPatch></gml:patches>
	  						</gml:Surface>
						</gml:surfaceMember>
    					</fmicov:phenomenonArea>
				</om:result>
			</omso:GridSeriesObservation>
		</wfs:member>
	</wfs:FeatureCollection>
</myxml>
```