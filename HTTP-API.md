Data can be collected from KSP by using any HTTP client to make a request to the appropriate URL. The following example demonstrates how to construct such URL.

    http://<ip-address>:<port>/telemachus/datalink?a=**v.alt**

The portion of the API call in bold is known as the _API string_ and is used to identify values or functions within KSP. These _API strings_ can be chained together using the & character, an example is shown below.

    http://<ip-address>:<port>/telemachus/datalink?**a**=v.alt&**b**=v.missionTime

The above example will return the corresponding altitude and mission time values from KSP as a JSON formatted string. The attribute names in the returned JSON will match the identifiers (marked in bold) before the assignment character. An example of the returned data is given below.

    {"a":94644.1533377647,"b":266.080000005793}

If an API string does not exist, then an internal server error page will be returned instead.

### Available API Strings

The API strings which are currently supported can be discovered by reading the [DataLinkHandlers](https://github.com/richardbunt/Telemachus/blob/master/Telemachus/src/DataLinkHandlers.cs) source file.


