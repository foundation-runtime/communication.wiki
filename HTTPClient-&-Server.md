<style>
div.warn {    
    background-color: #fcf2f2;
    border-color: #dFb5b4;
    border-left: 5px solid #dfb5b4;
    padding: 0.5em;
    }
 </style>

#HTTP Client

Foundation Communication supports a simple API that wraps standard HTTP client interactions. The idea behind the API is to supply an easy-to-use modern API that will enable working with multiple implementations. These can vary as long as they comply with the interfaces. Our current implementation are for latest Apache Client and Jetty Client.

Following is an explanation on how to use and configure the HTTP Client instance built by Foundation Infra.

##API

The Main building blocks are:

* HttpClient - The basic interface. This is a thread safe object that can and should be re-used across your application.
* HttpClientFactory - The factory used to build the HTTP Client. Each implementation library will have it's own specific Factory class.
* HttpRequest - An immutable object that holds all request related data.&nbsp;
* HttpResponse - An object holding all the relevant response data.

The factory API has many overloads that enable you to set default load-balancing on/off flag (this affects you if you call the execute method), inject configuration other than that used by configuration-lib library and change the strategy type (by default ROUND_ROBIN will be used).

The client can be used with full uri in case of external LB with known VIP or just access to a static resource on the WAN. For this, call the executeDirect method or execute if in the factory you instructed the library to build a non LB client. Calling executeWithLoadBalancer will ensure full usage of client side LB.


You should acquire an instance by using the following code. Notice the usage of request uri instead of url:

```java
HttpClient clientTest = ApacheHttpClientFactory.createHttpClient("muku");

        HttpRequest request = HttpRequest.newBuilder()
                .httpMethod(HttpMethod.GET)
                .contentType("text/html")
                .uri("/my/path/to/resource")
                .header("H1","header 1 value 1")
                .header("H1","header 1 value 2")
                .header("H2","header 2 value")
                .queryParams("hhid","1223479")
                //.lbKey("") - optionally add a key to use with sticky servers
                .build();

        HttpResponse response = clientTest.executeWithLoadBalancer(request);

        LOGGER.info(response.getResponseAsString());{code}
```

You can also run an async request:

```java
private static class MyResponseHandler implements ResponseCallback<ApacheHttpResponse>{
        @Override
        public void completed(ApacheHttpResponse response) {
            String responseAsString = response.getResponseAsString();
            LOGGER.info(responseAsString );        }

        @Override
        public void failed(Throwable e) {
            LOGGER.error(e);        }

        @Override
        public void cancelled() {
            //not implemented        }
    }
```

Async example:

```java
        HttpClient clientTest = ApacheHttpClientFactory.createHttpClient("clientTest", LoadBalancerStrategy.STRATEGY_TYPE.FAIL_OVER);
        HttpRequest request = HttpRequest.newBuilder()
                .httpMethod(HttpMethod.GET)
                .uri("http://www.google.com")
                .build();


        clientTest.executeWithLoadBalancer(request, new MyResponseHandler());
```

##Configuration

The full set of parameters that you can use in the config.properties is listed here:


| **Key**                              | **Description**                      |
| ---------------- |-------------------------------------------------------------------------------------| 
| **\<apiName\>.\<index\>.host**       | The host name of the server being invoked.   |
| **\<apiName\>.\<index\>.port**       | The port the server is listening on. |
| **\<apiName\>.http.connectTimeout**  | The time (in millis) to wait before request is timed out in the client. **Default value is: 2500.**          |
| **\<apiName\>.http.idleTimeout**     | The timeout (in millis) for idle connections. **Default value is:     180000.**                            |
| **\<apiName\>.http.maxConnectionsPerAddress** | The maximum connections kept open per address (address is a server host:port pair). **Default value is:1000.**                              |
| **\<apiName\>.http.maxConnectionsTotal** | The maximum connections kept open globally for the entire client - supported only in Apache client.**Default value is: 3000.**          |
| **\<apiName\>.http.maxQueueSizePerAddress** | The maximum queue size of pending requests when all connections in the pool are currently used. **Default value is: 1000.**                    |
| **\<apiName\>.http.readTimeout**     | The time (in millis) to wait before request is timed out in the client. **Default value is: 5000.**          |
| **\<apiName\>.http.monitoringBaseUri** | A list of base Uri's. This list will be matched against the actual uri being served. If a match is found, the base Uri will be used as the  ApiName in monitoring of the server  connections. We do not recommended using any RegEx in this context and provide uri prefixes only - you should define the array like this:<br/>```\<apiName\>.http.monitoringBaseUri.1=/households<br/>\<apiName\>.http.monitoringBaseUri.2=/devices<br/>\<apiName\>.http.monitoringBaseUri.3=/whatever``` |
| **\<apiName\>.numberOfAttempts**     | The number of times to try and call a server before it will be  passivated. Each server will be called several times in case of a failure, in order to be sure that it failed for something that was not random. **Default value is: 3.**     |
| **\<apiName\>.retryDelay**           | The time (in millis) to wait between retries. In order to make sure that the server is not temporarily unstable or maybe failed due to a random reason, we wait for X milliseconds and try again. We recommend setting a small number here (no more than 1000-5000 milliseconds). **Default value is: 500.**                               |
| **\<apiName\>.waitingTime**          | The time (in millis) to wait after a server was passivated before trying to activate it again. This parameter is very important. We recommend setting it for a long period of      time. If a server passivated, it means that it timed out for X times. This means it is something fatal. We recommend setting this value for at least 60000 milliseconds (1 minute).**Default value is: 60000.** |
| **service.enableMultiHost**          | The client high availability will only work when this parameter is set to true. When set to false, no matter what the strategy is, the client will only connect to the first server in the list. This key  is used as is without the config prefix prefix. **Default value is: true.**|
| **service.http.client.exposeStatisticsToMonitor** | When set to true, client requests will be monitored. This key is used as is without the config prefix prefix. **Default value is: true.**  |

**Warning**

In HTTP client Jetty implementation, the read timeout clock starts "ticking" the moment  you start the "send" sequence. This means that you may encounter read timeouts when in fact you have a connection problem - e.g., the server is down. To avoid these false positives, we've changed the default values so the retries multiplied by retry delay will enable acknowledgement of the connection IO error before a timeout occurred.     

**Note**

When using Foundation configuration with CCP compatibility (i.e., you have a configSchema.xml file to hold your default configuration), you can easily get the above parameter table by using the "base" notation. See here for more info.

Usage example for HTTP Client:
```xml
<Parameter name="service.myHttpClient" base="service.http.client.base" description="my client description" type="STRUCTURE">
	<DefaultValue>
		<StructureValue>
			<StructureMemberValue name="server">
				<StructureValue index="1">
					<StructureMemberValue name="host" value="<your http server host>" />
					<StructureMemberValue name="port" value="<your http server port>" />
				</StructureValue>
			</StructureMemberValue>
		</StructureValue>
	</DefaultValue>
</Parameter>
```

This will take the structure member definition that the http server supports from the "service.http.base" base and add it to your specific http server definition. Now you only need to override any values you want (usually, you should at least override the port).

##HTTPS Support

You can pass in the configuration a keystore path and password and truststore path and password. Doing so will enable client side ssl support.

##Monitoring

Currently not support until monitoring library is added to foundation library stack.


#HTTP Server

##API

The API currently provides easy to use wrap over an embedded&nbsp;[Jetty server|http://www.eclipse.org/jetty/]. We currently support both latest Jetty 9 and latest Jetty 8.

The idea behind this library is to support common configuration options for HTTP servers as well add support for a common set of filters as detailed below

###Start Server

There are several APIs that start an HTTP server. You can find them in JettyHttpServerFactory class. All the methods are called "startHttpServer". Refer to the javadoc for more info.

**Note**

The "serviceName" method parameter is used as a logic name for the server. This way we can support multiple servers within the same process. This name will be also used in the configuration section as detailed below.

###Stop Server

If needed, you can stop the server using the API: JettyHttpServerFactory.stopHttpServer.

###Filters

CAB communication brings a set of filters with the HTTP server:

* **HTTP Method Filter**: Rejects the request with "Method Not Allowed" (405) HTTP status, if the client is trying to access the server on a not allowed method.
* **Availability Filter**: Rejects the request with "Server Busy" (503) HTTP status, if there is no available thread to handle it.
* **FlowContext Filter**: Set the request's flow context to the value of the FLOW_CONTEXT HTTP header, if available, in order to trace request across CAB servers. If it is not supplied by the client, the filter will create a new FlowContext.
* **Ping Filter**: If the request contains the NDS-Proxy-Ping header, return 200 without actually processing the request. Good for heartbeats, etc.
* **Monitoring Filter**: A filter that wraps calls to standard Foundation monitoring "Services" interface.-&nbsp;Waiting for monitoring lib to be integrated in foundation libraries
* **Request Validity Filter**: Validates the request and verifies its length doesn't exceeds a configurable limit.
* **Trace Filter**: Logs request and response to the log file. *currently only supported in the Jetty 8 version.*
* **Cross Origin Filter**: Support for [CORS|http://en.wikipedia.org/wiki/Cross-origin_resource_sharing].


##Configuration

Following are the configuration parameters and their defaults.

**Note**

When using Foundation configuration with CCP compatability (i.e., you have a configSchema.xml file to hold your default configuration), you can easily get the below parameter table by using the "base" notation. See here for more info. {info}

Usage example for HTTP Server:

```xml
<Parameter name="myHttpServer" base="http.base" description="my server description" type="STRUCTURE">
    <DefaultValue>
        <StructureValue>
	    <StructureMemberValue name="http.port" value="12345" />
        </StructureValue>
    </DefaultValue>
</Parameter>
```

This will take the structure member definition that the http server supports from the "http.base" base and add it to your specific http server definition. Now you only need to override any values you want (usually at least override the port).

| **Key**                              | **Description**                      |
| ---------------- |-------------------------------------------------------------------------------------| 
| **\<serviceName\>.http.isBlockingChannelConnector** | Determines whether BlockingChannelConnector shouls be used. Useful for few busy connections on the server. See here|http://wiki.eclipse.org/Jetty/Reference/Jetty_Architecture] for more info. **Default value is: false.** |
| **\<serviceName\>.http.host** | http server host - Useful when binding with specific NIC or for VIP support. **Default value is: local ip address.** |
| **\<serviceName\>.http.port** | http server port. **Default value is: 8080.** |
| **\<serviceName\>.http.minThreads** | Minimal number of http server worker threads. **Default value is: 100.** |
| **\<serviceName\>.http.maxThreads** | Maximum number of http server worker threads. **Default value is: 1000.** |
| **\<serviceName\>.http.connectionIdleTime** | Idle time (in millis) after which the connection will be closed. **_Note_**: Closing connection Idle Timeout is logged in Jetty logging only on debug level with log4j.logger.org.eclipse logger set to 'debug' in log4j.properties, **Default value is: 300000.** |
| **\<serviceName\>.http.serviceDescription** | A description of the service used for monitoring purposes. |
| **\<serviceName\>.http.requestHeaderSize** | The max header size allowed for incoming requests. **Default value is: 6144 (6K).** |
| **\<serviceName\>.http.numberOfAcceptors** | The number of acceptors (listener threads) that handle the server. We recommend not setting more than twice the number of cores. **Default value is: 1.** |
| **\<serviceName\>.http.acceptQueueSize** | The TCP layer Socket backlog. Used when writes are faster than reads. **Default value is: 0.** |


###Filter Configuration

Foundation communication provides a set of filters to the HTTP server. Following are the filter configurations:

| **Filter **    |**Key**    | **Description**                      |
| ---------------- | ---------------- |-------------------------------------------------------------------------------------| 
| **AvailabilityFilter** | \<serviceName\>.http.availabilityFilter.isEnabled | Determines whether the 'Availability Filter' is enabled or not. **Default value is: true.** |
| **FlowContextFilter** | \<serviceName\>.http.flowContextFilter.isEnabled | Determines whether the 'FlowContext Filter' is enabled or not. **Default value is: true.** |
| **PingFilter** | \<serviceName\>.http.pingFilter.isEnabled | Determines whether the 'Ping Filter' is enabled or not. **Default value is: true.** |
| **PingFilter** | \<serviceName\>.http.pingFilter.enableLogging | Determines whether the logging in 'Ping Filter' is enabled or not. **Default value is: false.** |
| **MonitoringFilter** | \<serviceName\>.http.monitoringFilter.isEnabled | Determines whether the 'Monitoring Filter' is enabled or not. **Default value is: true.** |
| **MonitoringFilter** | \<serviceName\>.http.monitoringFilter.className | Enables option to replace the monitoring filter. This class must extend MonitoringFilter created by infra and use the same constructor. |
| **MonitoringFilter** | \<serviceName\>.http.monitoringFilter.uniqueUriMonitoringEnabled | Enables option to instruct the basic MonitoringFilter to create a monitoring service for each unique URI. Should only be used for HTTP server that server a few static uri's. **Default value is: false.** |
| **MonitoringFilter** | \<serviceName\>.http.monitoringFilter.baseUri | A list of base Uri's. This list will be matched against the actual uri being served. If a match is found the base Uri will be used as the serviceName in monitoring of the services. We recommend not using any RegEx in this context and provide uri prefixes only - you should define the array like this:```\<serviceName\>.http.httpMethodFilter.baseUri.1=/households \<serviceName\>.http.httpMethodFilter.baseUri.2=/devices \<serviceName\>.http.httpMethodFilter.baseUri.3=/whatever```|
| **HttpMethodFilter** | \<serviceName\>.http.httpMethodFilter.isEnabled | Determines whether the 'HTTP Method Filter' is enabled or not. **Default value is: true.** |
| **HttpMethodFilter**  | \<serviceName\>.http.httpMethodFilter.methods | List of HTTP methods that are NOT allowed to be used when accessing the resources - you should define the array like this: ```\<serviceName\>.http.httpMethodFilter.methods.1=GET \<serviceName\>.http.httpMethodFilter.methods.2=POST \<serviceName\>.http.httpMethodFilter.methods.3=PUT ``` |
| **RequestValidityFilter** | \<serviceName\>.http.requestValidityFilter.isEnabled | Determines whether the 'Request Validity Filter' is enabled or not. **Default value is: true.** |
| **RequestValidityFilter**  | \<serviceName\>.http.requestValidityFilter.maxContentLength | Maximum content length allowed (enforced by RequestValidityFilter). **Default value is: 100000.** |
| **TraceFilter** | \<serviceName\>.http.traceFilter.isEnabled | Determines whether the 'Trace Filter' is enabled or not. **Default value is: false.** |
| **TraceFilter**  | \<serviceName\>.http.traceFilter.maxBodyLength | Maximum body length to be logged when using trace filter. **Default value is: 1024.** |
| **TraceFilter**  | \<serviceName\>.http.traceFilter.textContentTypes | Text content types list - Specifies the content types of message bodies to be logged as ascii text when the Trace Filter is enabled and log4j is configured accordingly. If there is no match between the content types in the list and the actual content received in a request/response, the body will be logged according to the default HEX string format. When not using CCP - you should define the array like this: ```\<serviceName\>.http.traceFilter.textContentTypes.1=text/html \<serviceName\>.http.traceFilter.textContentTypes.2=text/xml \<serviceName\>.http.traceFilter.textContentTypes.3=application/json```. **Warning***: You must add all content types you may be handling to this list. Otherwise all your data will be logged in Hex format.|
| **TraceFilter**  | \<serviceName\>.http.traceFilter.printInHex | When set to true binary data will be turned into hex. **Default value is: false.** |
| **CrossOriginFilter** | \<serviceName\>.http.crossOriginFilter.isEnabled | Determines whether the 'Cross Origin Filter' is enabled or not. **Default value is: false.** |
| **CrossOriginFilter** | \<serviceName\>.http.crossOriginFilter.allowedOrigins | List of origins that are allowed to access the resources. **Default value is '**'**, meaning all origins - you should define the array like this: ```\<serviceName\>.http.crossOriginFilter.allowedOrigins.1=\<serviceName\>.http.crossOriginFilter.allowedOrigins.2=\<serviceName\>.crossOriginFilter.allowedOrigins.3=``` |
| **CrossOriginFilter** | \<serviceName\>.http.crossOriginFilter.allowedMethods | List of HTTP methods that are allowed to be used when accessing the resources - you should define the array like this: ```\<serviceName\>.http.crossOriginFilter.allowedMethods.1=\<serviceName\>.http.crossOriginFilter.allowedMethods.2=\<serviceName\>.crossOriginFilter.allowedMethods.3=``` |
| **CrossOriginFilter** | \<serviceName\>.http.crossOriginFilter.allowedHeaders | List of HTTP headers that are allowed to be specified when accessing the resources - you should define the array like this: ```\<serviceName\>.http.crossOriginFilter.allowedHeaders.1=\<serviceName\>.http.crossOriginFilter.allowedHeaders.2=\<serviceName\>.crossOriginFilter.allowedHeaders.3=``` |
| **CrossOriginFilter** | \<serviceName\>.http.crossOriginFilter.preflightMaxAge | The number of seconds that preflight requests can be cached by the client |
| **CrossOriginFilter** | \<serviceName\>.http.crossOriginFilter.allowCredentials | Indicates whether the resource allows requests with credentials |
| **CrossOriginFilter** | \<serviceName\>.http.crossOriginFilter.exposedHeaders | List of HTTP headers that are allowed to be exposed on the client - you should define the array like this: ```\<serviceName\>.http.crossOriginFilter.exposedHeaders.1=\<serviceName\>.http.crossOriginFilter.exposedHeaders.2=\<serviceName\>.crossOriginFilter.exposedHeaders.3=``` |
| **CrossOriginFilter** | \<serviceName\>.http.crossOriginFilter.chainPreflight | If true preflight requests are chained to their target resource for normal handling (as an OPTION request). Otherwise the filter will respond to the preflight |


###HTTPS Support

Use the overloads in the Factory API to pass in the keystore and truststore path and password.
