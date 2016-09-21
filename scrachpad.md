<b> Query handler parameters </b>
As  mentioned earlier, usually the query handlers do not  directly use the parameters coming in the WFS requests. In practice, the request parameters and the named parameters are mapped into the stored query parameters defined by the "handler_params" attribute, which is defined as the _HandlerParam_ structure. This structure defines all the parameters needed by the query handler in order to execute the requested query. 

The main idea of the _HandlerParam_ structure is that it  can contain information that was received in the WFS request as well as some additional information that did not come in the requests. This additional information can be delivered to the query handler in the same way as the other query parameters. The parameters defined in the _HandlerParam_ structure depends on the query handler used  as  different query handlers use different parameters.

The _HandlerParam_ structure supports two basic parameter types: 1) scalar and 2) array. If the parameter type is "scalar" then the parameter has only one value. If the parameter type is "array" then the parameter value is actually an array of values. Notice that the length of this array might be zero i.e. in this case there are no values in the array. The array index starts from 0. So, the second value has index 1, the third value has index 2, etc.

The value of a query parameter can be defined as 1) a constant value 2) a value mapped from a WFS request parameter 3) a value mapped from a named parameter

1. Query parameters with constant values

The simplest way to define the parameters for the query handler is to use constant values. The example below demonstrates how to define query parameters with constant values. 
<pre><code>
	handler_params: 
	{
        	beginValue = 100;				// Integer constant (scalar)
		title = "My string title";			// String constant (scalar)
        		sum = 123.45;				// Float constant (scalar)
		myIntArray = [1,2,3,4];			// Array of integers
		myStringArray = ["Mon","Tue","Wed"];	// Array of strings
		myFloatArray = [1.00,1.25,2.00,2.13];	// Array of floats
	};
</code></pre>

2. Query parameters mapped from the WFS request parameters

Technically it is possible to define queries which do not need any parameters delivered in the WFS request. For example, we could have a query that returns all the city names in Finland. In this kind of query we can define all required query parameters in the configuration file and no parameters need to be delivered in the request.

However, if we want to make queries more user friendly then some of the query parameters need to be delivered in the request. For example, we could have a query that returns all the city names in a given country. In this case, the country name / identifier needs to be delivered as a request parameter. 
In practice, the request parameters are mapped to the query parameters, which are delivered to the correct query handler. The query handler uses these query parameters for executing the query.

The example below demonstrates how the WFS request parameters are mapped into the query parameters use by the query handler. 
<pre><code>

	handler_params: 
	{
		// The request parameter ("begin") is mapped to the query parameter ("myBegin").
        	myBegin = "${begin }";
			
		// The request parameter ("end") is mapped to the query parameter ("myEnd") and its default value is "now".
        	myEnd = "${end:now }";	
		
		// The request parameter ("width") is mapped to the query parameter ("myWidth") and its default value "100".
        	myWidth = "${width:100}";
		 
		// The request parameter ("height") is mapped to the query parameter ("myHeight")
        	myHeight = "${height}";
			
		// The array element (index = 2) in the request parameter ("val") is mapped to the query parameter ("myVal") and its default value is "222".
        	myVal = "${val[2]:222}";
			
		//The array elements (indexes = 2, 4, 7) in the request parameter ("val") is mapped to the query parameter ("myArray") as a value array.
        	myArray = "[${val[2]}, ${val [4]}, ${val[7]}]"; 

		//The request parameter ("debug") is mapped to the query parameter ("myDebug") without the request parameter name checking.
        	myDebug = "%{debug}";	
	};		

</code></pre>

Tt is also possible to define a default value for the query parameter. This value is  used if the request does not contain the parameter that was used in the mapping.

Notice that the last parameter mapping uses '%' character instead of '$' character. This means that the name of the mapped request parameter does not need to be defined as a request parameter in the configuration file (See "parameters" attribute"). This makes possible to use undefined parameters in the WFS request, which might be useful  when the stored queries are developed or debugged.

On the other hand, when using '$' character then the request parameter must be defined in the configuration file as a request parameter. If the parameter cannot be found then the situation is seen as a fatal configuration error.

3. Query parameters mapped from the named parameters
The parameter definitions in the _HandlerParam_ structure can also contain references to the named parameters that are defined in the _NamedParam_ structures. This is demonstrated in the example below. 
<pre><code>

	named_params : 
	(
   		{ name = "n_name"; def ="My name"; },
		{ name = "n_origBoundary"; def = ["%{origEnvelope}"]; },
		{ name = "n_width"; def = "200"; },
		{ name = "n_height"; def = "%{height:300}"; },
		{ name = "n_defaultBoundingBox"; def = "20.0, 60.0, 30.0, 70.0, EPSG::4326"; }
	);

	handler_params : 
	{
        	myBBox = "${bbox > n_defaultBoundingBox}";	//The request parameter ("bbox") is mapped to the query parameter ("myBBox"). If the request										
                                                               // parameter is missing then the value of the named parameter "n_defaultBoundingBox" is used.
	};
</code></pre>
