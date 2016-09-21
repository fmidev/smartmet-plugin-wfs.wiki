<b> Query handler parameters </b>
As  mentioned earlier, usually the query handlers do not  directly use the parameters coming in the WFS requests. In practice, the request parameters and the named parameters are mapped into the stored query parameters defined by the "handler_params" attribute, which is defined as the _HandlerParam_ structure. This structure defines all the parameters needed by the query handler in order to execute the requested query. 

The main idea of the _HandlerParam_ structure is that it  can contain information that was received in the WFS request as well as some additional information that did not come in the requests. This additional information can be delivered to the query handler in the same way as the other query parameters. The parameters defined in the _HandlerParam_ structure depends on the query handler used  as  different query handlers use different parameters.

The _HandlerParam_ structure supports two basic parameter types: 1) scalar and 2) array. If the parameter type is "scalar" then the parameter has only one value. If the parameter type is "array" then the parameter value is actually an array of values. Notice that the length of this array might be zero i.e. in this case there are no values in the array. The array index starts from 0. So, the second value has index 1, the third value has index 2, etc.

The value of a query parameter can be defined as 

	1) a constant value

	2) a value mapped from a WFS request parameter 

	3) a value mapped from a named parameter

1. Query parameters with constant values

The simplest way to define the parameters for the query handler is to use constant values. The example below demonstrates how to define query parameters with constant values. 


