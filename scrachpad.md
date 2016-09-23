1. Check that there is the "wfs" entry listed in the "plugins" attribute. If not, add it.
<pre><code> 
plugins = ["wfs"]
</code> </pre>

2.  Check that the "engines" attribute contains all the required engines (QEngine, GeoEngine, ObsEngine, GIS,Contour"). Notice that the "geoengine" entry must be before the "obsengine" entry because of some linking reasons such as  ObsEngine uses GeoEngine's functions.
<pre><code> 
engines = ["qengine","geoengine","obsengine","gis","contour"]
</code> </pre>

3. Check that there is a dedicated configuration entry for the WFS plugin. In this entry we can disable or enable the usage of the WFS plugin. In addition, we can define the name and path of the configuration file for the WFS plugin.


3. Check that there is a dedicated configuration entry for the WFS plugin. In this entry we can disable or enable the usage of the WFS plugin. In addition, we can define the name and path of the configuration file for the WFS plugin.


3.  Check that there is a dedicated configuration entry for the WFS plugin. In this entry we can disable or enable the usage of the WFS plugin. In addition, we can define the name and path of the configuration file for the WFS plugin.



|Name  | Type | Description |
|------|------|--------------|
|param_id|string[]|An array of parameter identifiers.|
|probabilityUnit|string|The probability unit (for example "percent")|
|precipitationIntensityLight|string|A symbolic name for the light precipitation intensity.  |
|precipitationIntensityModerate|string|A symbolic name for the moderate precipitation intensity.|
|precipitationIntensityHeavy|string|A symbolic name for the heavy precipitation intensity.|
|&lt;param_id&gt;|_ProbParam_|There is one _ProbParam_ structure for the each parameter listed in the "param_id" attribute.|


<b>Configuration file</b>

|Attribute | Type | Description |
|------|------|--------------|
|url|string|The URL (or actually the URL path) of the plugin (for example "/wfs").|
|languages|string[]|An array of the supported languages ("eng", "fin", "swe", etc.). The first language in the array is used as the default language. At least 1 language must be specified.|
|storedQueryConfigDirs|string[]|An array of directories where the stored query configuration files are searched. All "*.conf" files in these directories are read and interpreted as a stored query configuration. If these configuration files contains errors (parsing fails, mandatory parameters are missing, etc.) then the SmartMet server does not start.|
|storedQueryTemplateDir|string|The directory where the CTPP templates are searched. This directory is used for looking up the CTPP template files when the relative path of the template files is specified.|
|storedQueryRestrictions|bool|This attribute defines weather the stored query restrictions (e.g. check time interval, max stations in result) should be used. The default is true.|
|featuresDir|string|The directory of the features description files.|
|crsDefinitionDir|string|The directory of the CRS files.|

<h4>4.3 4.4 Feature description files</h4>

According to the WFS 2.0 standard, the WFS interface must support the "GetCapabilities" request. The response for this request tells what kind of capabilities the current WFS interface implementation has. In this case the WFS plugin is the implementation and it should send the response to the caller.

The WFS plugin features are described in the feature descriptions files. The directory of these files  is defined with the "featuresDir" attribute in the plugin's configuration file. 

A typical feature description file looks like this:

<pre><code>
name = "wp:RainPrecipitation";

	xmlType = "RainPrecipitation";
	xmlNamespace = "http://xml.fmi.fi/namespace/aviation-weather/special-products/2015/09/29";
	xmlNamespaceLoc = "http://xml.fmi.fi/schema/aviation-weather/special-products/2015/09/29/WinterPrecipitation.xsd";

	title:
	{
		eng = "Winter weather index probabilities";
		fin = "Talvisäändeksin todennäisyydet";
	};

	abstract:
	{
		eng = "Winter weather index probabilities.";
		fin = "Talvisääindeksin todennäkösyydet.";
	};

	defaultCRS =  "EPSG:4326";
	otherCRS = [];

</code></pre>


The feature description file can contain the following attributes:

<b>Feature description file</b>

|Attribute | Type | use |Description |
|----------|------|-----|-------------|
|name|string|mandatory|The internal name of the feature. This name is usually referred from the "returnTypeNames" attribute used in stored query configuration files.|
|xmlType|string|mandatory|The XML type (top element name) of the returned element. The type is expressed without the namespace or the namespace prefix.|
|xmlNamespace|string|mandatory|The XML namespace of the returned element type. |
|xmlNamespaceLoc|string|optional|The XML namespace location. |
|title|string with translations|mandatory|The title of the feature.|
|abstract|string with translations|mandatory|A detailed description of the feature|
|defaultCRS|string|mandatory|The default coordinate projection. |
|otherCRS|string[]|optional|An array of available coordinate projections.|
|boundingBox|double[4]|optional|The default coordinate bounding box.|

