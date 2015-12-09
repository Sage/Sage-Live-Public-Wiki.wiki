### Overview

This example connect to a Salesforce Org using SF oAuth and makes a REST request to an APEX REST Service for both GET and POST.

<pre>

public with sharing class DONOTPACKAGE_WFM
{
	public static string Authenticate()
    {
        Sage_API_API_Helper_1_0 apiHelper = new Sage_API_API_Helper_1_0();
        
        return apiHelper.OAuthAuthenticate('AUTH_ENDPOINT', 'GRANT_TYPE', 'CLIENT_KEY', 'CLIENT_SECRET', 'USERNAME', 'PASSWORD');        
    }
    
    public static void GetRequest()
    {
        Sage_API_API_Helper_1_0 apiHelper = new Sage_API_API_Helper_1_0();
        
        string token = Authenticate();
        
        Map&lt;string, string&gt; headers = new Map&lt;string, string&gt;();
        headers.put('Authorization', 'Bearer ' + token);
        
        string apiEndpoint = 'GET_URI';
        
        HttpRequest request = apiHelper.GetRESTRequest(apiEndpoint, 'GET', NULL, headers);
                
        string responseBody = apiHelper.GetRESTResponse(request);
        
        List&lt;Sage_API_Dimension_1_0&gt; dimensions = (List&lt;Sage_API_Dimension_1_0&gt;)JSON.deserialize(responseBody, List&lt;Sage_API_Dimension_1_0&gt;.class);
    }
    
    public static void PostRequest()
    {
        Sage_API_API_Helper_1_0 apiHelper = new Sage_API_API_Helper_1_0();
        
        string token = Authenticate();
        
        Map&lt;string, string&gt; headers = new Map&lt;string, string&gt;();
        headers.put('Authorization', 'Bearer ' + token);
        
        string apiEndpoint = 'POST_URI';
        
        string body = '{ "names": [ "API Test 1", "API Test 2", "API Test 3" ] }';
        
        HttpRequest request = apiHelper.GetRESTRequest(apiEndpoint, 'POST', body, headers);
                
        string responseBody = apiHelper.GetRESTResponse(request);
        
        List&lt;Sage_API_Dimension_1_0&gt; dimensions = (List&lt;Sage_API_Dimension_1_0&gt;)JSON.deserialize(responseBody, List&lt;Sage_API_Dimension_1_0&gt;.class);
    }
}

</pre>

**Parent Page**
* [ISV Guide](https://github.com/Sage/Sage-Live-Public-Wiki/wiki/ISV-Guide)