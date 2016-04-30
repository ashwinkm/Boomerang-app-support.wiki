## Script

**boomerang.getRequest(['request name'])**

Returns a request object.

    {
      "url"      : "string",
      "method"   : "string",
      "body"     : "string",
      "headers"  : object,
      "response" : {
    		"body"    : "string",
    		"headers" : object,
    		"status"  : {
    			"code"    : number,
    			"message" : "string"
    		}
    	}
    }


Example:

    boomerang.getRequest();

returns current request object.

    boomerang.getRequest('RequestName');

returns specified request from the current operation or collection.

    boomerang.getRequest('OperationName.RequestName');

returns specified request from the current service.

    boomerang.getRequest('"Service Name".OperationName."Request Name"');

returns specified request from the current project.


----------
**boomerang.setEnvironmentVariable('key', value)**

Sets an environment variable.

You can store any type of data in the variable. Such as string, number, boolean, object or array.

This data can be used for [Mustache](https://github.com/janl/mustache.js) templating in your request. 

For example in the payload editor you can use the variables like this: 

string/number/boolean

    {{base_url}}
    {{zipcode}}

object

    {{user.name}}
    {{user.address.city}}

array of objects

    {{#users}}
    <fullname>{{name}}</fullname>
    <email>{{email}}</email>
    {{/users}}

array of strings or numbers

    {{#names}}
     <fullname>{{.}}</fullname>
    {{/names}}


----------

**boomerang.getEnvironment()**

returns pre-defined environemnt object.


----------

**boomerang.xPath('xml', 'path', [ns], [isPrefixRequired])**

XPath, the XML Path Language, is a query language for selecting nodes from an XML document.
This method returns result as JSON object.

Arguments:

1). xml  {string}: XML document. 
		  Ex: Request/response XML.
		  
2). path {string}: string representing the XPath to be evaluated.
		  Ex: `x:Envelope/x:Body/ns:CartAdd/ns:AWSAccessKeyId` .
		  
3). ns   {object}(optional): It will be used to resolve prefixes within the XPath, so that they can be matched with the document. 
							

    var ns = {
				"w3": "http://www.w3.org/2000/xmlns/",
				"x": "http://schemas.xmlsoap.org/soap/envelope/",
				"ns": "http://webservices.amazon.com/AWSECommerceService/2011-08-01"
    };
			
4). isPrefixRequired {boolean}(optional): If passed true, method will return the object names with namespace prefixes. Ex: "ns:AWSAccessKeyId" otherwise "AWSAccessKeyId" .


**boomerang.xPathIgnoreNS('xml', 'path')**

This method ignores all the namespaces in the XML document and allows you to evaluate the xpath without using the namespace prefixes.

Ex Path:  `Envelope/Body/CartAdd/AWSAccessKeyId`


----------

**boomerang.xml2Json('xml', [isPrefixRequired])**
    converts XML string to JSON object

Arguments:

1. xml  {string}: XML document. Ex: Request/response XML.
1. isPrefixRequired {boolean}(optional): If passed true, method will return the object names with namespace prefixes. Ex: "ns:AWSAc otherwise "AWSAccessKeyId" cessKeyId".	  

----------

**boomerang.setNextRequest('Request Name', [delay])**

Use this method to automatically run next request after the execution of current request.

Arguments:

1. RequestName  {string}: name of the next request. 
1. delay {number}(optional): number of milliseconds to wait before executing the next request. 	  

----------

**boomerang.uuid()**

Generates UUID/GUID.

Ex result: `3b8d78d8-cc61-43fc-8bec-fa91d3a11dbf`