<h3>Stored queries </h3>
<h4> Configuration file </h4>
Each stored query has its own configuration file that contains all the necessary information needed to call and execute the stored query. So, in order to  implement a new stored query, the first thing to do is to create a configuration file for the query.

A typical stored query configuration file looks like this:
<pre><code>
disabled = false;
	id = "fmi::forecast::ecmwf::surface::coverage::temperature";
	constructor_name = "wfs_coverage_query_handler_factory";
	template = "coverage_countours.c2t";
	expiresSeconds = 21600;

	title :
	 {
		eng = "Weather parameter coverage as GML-contours";
 <om:observedProperty xlink:href=“http://127.0.0.1:8080/meta?observableProperty=forecast&param=temperature”/>

      <om:featureOfInterest>

        <sams:SF_SpatialSamplingFeature gml:id=“spatial-sampling-feature-wfs-member-1”>

          <sam:sampledFeature/><!—Sampling feature is actually a requested bbox—>

          <sams:shape>

            <gml:Polygon gml:id=“spatial-sampling-feature-requested-bounding-box-wfs-member-1”>

              <gml:exterior><gml:LinearRing><gml:coordinates>

                61.000000,21.000000 62.000000,21.000000 62.000000,22.000000 61.000000,22.000000 61.000000,21.000000

              </gml:coordinates></gml:LinearRing></gml:exterior>

            </gml:Polygon>

</code></pre>