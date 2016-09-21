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
</code></pre>