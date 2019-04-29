Currently, Shepherd provides SDK in Java. [Shepherd Java SDK](https://github.com/devvsda/shepherd/tree/master/shepherd-client)

**In this wiki, I will explain how to use SDK for different use-cases.**

# Register Client :

```ShepherdResponse shepherdResponse = shepherdClient.registerClient("dominos");```

## Response :

If no such client exists, 

```
{  
   "resource_name":"REGISTER_CLIENT",
   "response_time":"2019-04-29 19:04:37",
   "server_name":"Hiteshs-MacBook-Pro.local",
   "message":null,
   "error_message":"Username dominos already exists.",
   "response_data":null
}
```


If given client already exists, 

```
{  
   "resource_name":"REGISTER_CLIENT",
   "response_time":"2019-04-29 19:04:37",
   "server_name":"Hiteshs-MacBook-Pro.local",
   "message":null,
   "error_message":"Username dominos already exists.",
   "response_data":null
}
```

## Create Endpoint :

```
String graphFilePath = "./src/test/resources/sample_workflow.xml";
String endpointFilePath = "./src/test/resources/workflow_configuration.json";

ShepherdResponse registerEndpointResponse = shepherdClient.registerEndpoint("dominos", "logistics_dev", graphFilePath, endpointFilePath);
```

Response :

If endpoint doesn't exists :

```
{  
   "resource_name":"REGISTER_ENDPOINT",
   "response_time":"2019-04-29 19:14:31",
   "server_name":"Hiteshs-MacBook-Pro.local",
   "message":"Registered endpoint successfully",
   "error_message":null,
   "response_data":{  
      "endpointId":11
   }
}
```

If endpoint already exists :

```{  
   "resource_name":"REGISTER_ENDPOINT",
   "response_time":"2019-04-29 19:13:33",
   "server_name":"Hiteshs-MacBook-Pro.local",
   "message":null,
   "error_message":"Endpoint with name : logistics_dev already exists for client dominos",
   "response_data":null
}
```

