HTTP Client
===========

Foundation Communication supports a simple API that wraps standard HTTP
client interactions. The idea behind the API is to supply an easy-to-use
modern API that will enable working with multiple implementations. These
can vary as long as they comply with the interfaces. Our current
implementation are for latest Apache Client and Jetty Client.

Following is an explanation on how to use and configure the HTTP Client
instance built by Foundation Infra.

API
---

The Main building blocks are:

-   HttpClient - The basic interface. This is a thread safe object that
    can and should be re-used across your application.
-   HttpClientFactory - The factory used to build the HTTP Client. Each
    implementation library will have it's own specific Factory class.
-   HttpRequest - An immutable object that holds all request related
    data. 
-   HttpResponse - An object holding all the relevant response data.

The factory API has many overloads that enable you to set default
load-balancing on/off flag (this affects you if you call the execute
method), inject configuration other than that used by configuration-lib
library and change the strategy type (by default ROUND\_ROBIN will be
used).

The client can be used with full uri in case of external LB with known
VIP or just access to a static resource on the WAN. For this, call the
executeDirect method or execute if in the factory you instructed the
library to build a non LB client. Calling executeWithLoadBalancer will
ensure full usage of client side LB.

You should acquire an instance by using the following code. Notice the
usage of request uri instead of url:

``` {.java}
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

        LOGGER.info(response.getResponseAsString());
```

You can also run an async request:

``` {.java}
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
        HttpClient clientTest = ApacheHttpClientFactory.createHttpClient("clientTest", LoadBalancerStrategy.STRATEGY_TYPE.FAIL_OVER);
        HttpRequest request = HttpRequest.newBuilder()
                .httpMethod(HttpMethod.GET)
                .uri("http://www.google.com")
                .build();


        clientTest.executeWithLoadBalancer(request, new MyResponseHandler());
```

Configuration
-------------

The full set of parameters that you can use in the config.properties is
listed here:

<div style="page-break-inside: avoid;">
<table border="1" cellpadding="2">
<tr>
<th width="40">
Key

</th>
<th width="500">
Description

</th>
</tr>
<tr>
<td>
<span>\<apiName\>.\<index\>.host</span>

</td>
<td>
The host name of the server being invoked.

</td>
</tr>
<tr>
<td>
<span>\<apiName\>.\<index\>.port</span>

</td>
<td>
The port the server is listening on.

</td>
</tr>
<tr>
<td>
<span>\<apiName\>.http.connectTimeout</span>

</td>
<td>
The time (in millis) to wait before request is time out in the client.
<b>Default value is: 2500</b>.

</td>
</tr>
<tr>
<td>
<span>\<apiName\>.http.idleTimeout</span>

</td>
<td>
The timeout (in millis) for idle connections. <b>Default value is:
180000</b>.

</td>
</tr>
<tr>
<td>
<span>\<apiName\>.http.maxConnectionsPerAddress</span>

</td>
<td>
The maximum connections kept open per address (address is a server
host:port pair). <b>Default value is: 1000</b>.

</td>
</tr>
<tr>
<td>
<span>\<apiName\>.http.maxQueueSizePerAddress</span>

</td>
<td>
The maximum queue size of pending requests when all connections in the
pool are currently used. <b>Default value is: 1000</b>.

</td>
</tr>
<tr>
<td>
<span>\<apiName\>.http.readTimeout</span>

</td>
<td>
The time (in millis) to wait before request is time out in the client.
<b>Default value is: 5000</b>.

</td>
</tr>
<tr>
<td>
<span>\<apiName\>.http.monitoringBaseUri</span>

</td>
<td>
A list of base Uri's. This list will be matched against the actual uri
being served. If a match is found the base Uri will be used as the
ApiName in monitoring of the server connections. It is recommended to
not use any RegEx in this context and provide uri prefixes only - you
should define the array like this:

``` {.ini}
<apiName>.http.monitoringBaseUri.1=/households
<apiName>.http.monitoringBaseUri.2=/devices
<apiName>.http.monitoringBaseUri.3=/whatever
.
.
.
```

<b><a href="#Monitoring_Based_On_Basic_Uri" title="">See the below
section for more info</a></b>

</td>
</tr>
<tr>
<td>
<span>\<apiName\>.numberOfRetries</span>

</td>
<td>
The number of times to try and call a server before it will be
passivated. Each server will be called several times in case of a
failure to be sure that it failed for something that was not random.
<b>Default value is: 3</b>.

</td>
</tr>
<tr>
<td>
<span>\<apiName\>.retryDelay</span>

</td>
<td>
The time (in millis) to wait between retries. In order to make sure that
the server is not temporarily unstable or maybe failed due to a random
reason we wait for X milliseconds and try again. It is advised to set a
small number here (no more than 1000-5000 milliseconds). <b>Default
value is: 500</b>.

</td>
</tr>
<tr>
<td>
<span>\<apiName\>.waitingTime</span>

</td>
<td>
The time (in millis) to wait after a server was passivated before trying
to activate it again. This parameter is very important. It is advised to
set it for a long period of time. If a server passivated it means that
it timed out for X times. This means it is something fatal. It is
advised to set this value for at least 60000 milliseconds (1 minute).
<b>Default value is: 60000</b>.

</td>
</tr>
<tr>
<td>
<span>service.enableMultiHost</span>

</td>
<td>
The client high availability will only work when this parameter is set
to true. When set to false, no matter what the strategy is, the client
will only connect to the first server in the list. This key is used as
is without the config prefix prefix. <b>Default value is: true</b>.

</td>
</tr>
<tr>
<td>
<span>http.client.exposeStatisticsToMonitor</span>

</td>
<td>
When set to true client requests will be monitored. This key is used as
is without the config prefix prefix. <b>Default value is: true</b>.

</td>
</tr>
</table>
</div>
Usage example for HTTP Client:

``` {.xml}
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

This will take the structure member definition that the http server
supports from the "service.http.base" base and add it to your specific
http server definition. Now you only need to override any values you
want (usually, you should at least override the port).

HTTPS Support
-------------

You can pass in the configuration a keystore path and password and
truststore path and password. Doing so will enable client side ssl
support.

Monitoring
----------

Currently not support until monitoring library is added to foundation
library stack.

HTTP Server
===========

API
---

The API currently provides easy to use wrap over an
embedded [http://www.eclipse.org/jetty/ Jetty
server](http://www.eclipse.org/jetty/ Jetty server "wikilink"). We
currently support both latest Jetty 9 and latest Jetty 8.

The idea behind this library is to support common configuration options
for HTTP servers as well add support for a common set of filters as
detailed below

### Start Server

There are several APIs that start an HTTP server. You can find them in
JettyHttpServerFactory class. All the methods are called
"startHttpServer". Refer to the javadoc for more info.

### Stop Server

If needed, you can stop the server using the API:
JettyHttpServerFactory.stopHttpServer.

### Filters

CAB communication brings a set of filters with the HTTP server:

-   **HTTP Method Filter**: Rejects the request with "Method Not
    Allowed" (405) HTTP status, if the client is trying to access the
    server on a not allowed method.
-   **Availability Filter**: Rejects the request with "Server Busy"
    (503) HTTP status, if there is no available thread to handle it.
-   **FlowContext Filter**: Set the request's flow context to the value
    of the FLOW\_CONTEXT HTTP header, if available, in order to trace
    request across CAB servers. If it is not supplied by the client, the
    filter will create a new FlowContext.
-   **Ping Filter**: If the request contains the NDS-Proxy-Ping header,
    return 200 without actually processing the request. Good for
    heartbeats, etc.

''' '''{-}Monitoring Filter{-}{\*}-: A filter that wraps calls to
standard Foundation monitoring "Services" interface.- Waiting for
monitoring lib to be integrated in foundation libraries

-   **Request Validity Filter**: Validates the request and verifies its
    length doesn't exceeds a configurable limit.
-   **Trace Filter**: Logs request and response to the log file.
    **currently only supported in the Jetty 8 version.**
-   **Cross Origin Filter**: Support for
    [http://en.wikipedia.org/wiki/Cross-origin\_resource\_sharing
    CORS](http://en.wikipedia.org/wiki/Cross-origin_resource_sharing CORS "wikilink").

Configuration
-------------

Following are the configuration parameters and their defaults.

Usage example for HTTP Server:

``` {.xml}
<Parameter name="myHttpServer" base="http.base" description="my server description" type="STRUCTURE">
    <DefaultValue>
        <StructureValue>
        <StructureMemberValue name="http.port" value="12345" />
        </StructureValue>
    </DefaultValue>
</Parameter>
```

This will take the structure member definition that the http server
supports from the "http.base" base and add it to your specific http
server definition. Now you only need to override any values you want
(usually at least override the port).

<div style="page-break-inside: avoid;">
<table border="1" cellpadding="2">
<tr>
<th width="250">
Key

</th>
<th width="500">
Description

</th>
</tr>
<tr>
<td>
<span>\<serviceName\>.http.isBlockingChannelConnector</span>

</td>
<td>
Determins whether BlockingChannelConnector shouls be used. Useful for
few busy connections on the server.
<a class="externallink" href="http://wiki.eclipse.org/Jetty/Reference/Jetty_Architecture" rel="nofollow" title="http://wiki.eclipse.org/Jetty/Reference/Jetty_Architecture">See
here for more info</a> <b>Default value is: false</b>.

</td>
</tr>
<tr>
<td>
<span>\<serviceName\>.http.host</span>

</td>
<td>
http server host - useful when binding with specific NIC or for VIP
support. <b>Default value is: local ip address</b>.

</td>
</tr>
<tr>
<td>
<span>\<serviceName\>.http.port</span>

</td>
<td>
http server port. <b>Default value is: 8080</b>.

</td>
</tr>
<tr>
<td>
<span>\<serviceName\>.http.minThreads</span>

</td>
<td>
minimal number of http server worker threads. <b>Default value is:
100</b>.

</td>
</tr>
<tr>
<td>
<span>\<serviceName\>.http.maxThreads</span>

</td>
<td>
maximum number of http server worker threads. <b>Default value is:
1000</b>.

</td>
</tr>
<tr>
<td>
<span>\<serviceName\>.http.connectionIdleTime</span>

</td>
<td>
idle time (in millis) after which the connection will be closed.
<b>Default value is: 300000</b>.

</td>
</tr>
<tr>
<td>
<span>\<serviceName\>.http.serviceDescription</span>

</td>
<td>
A description of the service used for monitoring purposes.

</td>
</tr>
<tr>
<td>
<span>\<serviceName\>.http.requestHeaderSize</span>

</td>
<td>
The max header size allowed for incoming requests. <b>Default value is:
6144 (6K)</b>.

</td>
</tr>
<tr>
<td>
<span>\<serviceName\>.http.numberOfAcceptors</span>

</td>
<td>
description="the number of acceptors (listener threads) that handle the
server. It is advised not to set more than twice the number of cores.
<b>Default value is: 1</b>.

</td>
</tr>
<tr>
<td>
<span>\<serviceName\>.http.acceptQueueSize</span>

</td>
<td>
The TCP layer Socket backlog. Used when writes are faster than reads.
<b>Default value is: 0</b>.

</td>
</tr>
</table>
</div>
### Filter Configuration

Foundation communication provides a set of filters to the HTTP server.
Following are the filter configurations:

<div style="page-break-inside: avoid;">
<table border="1" cellpadding="2">
<tr>
<th>
Filter

</th>
<th width="70">
Key

</th>
<th width="500">
Description

</th>
</tr>
<tr>
<td>
AvailabilityFilter

</td>
<td>
<span>\<serviceName\>.http.availabilityFilter.isEnabled</span>

</td>
<td>
Determines whether the 'Availability Filter' is enabled or not.
<b>Default value is: true</b>.

</td>
</tr>
<tr>
<td>
FlowContextFilter

</td>
<td>
<span>\<serviceName\>.http.flowContextFilter.isEnabled</span>

</td>
<td>
Determines whether the 'FlowContext Filter' is enabled or not.
<b>Default value is: true</b>.

</td>
</tr>
<tr>
<td rowspan="2">
PingFilter

</td>
<td>
<span>\<serviceName\>.http.pingFilter.isEnabled</span>

</td>
<td>
Determines whether the 'Ping Filter' is enabled or not. <b>Default value
is: true</b>.

</td>
</tr>
<tr>
<td>
<span>\<serviceName\>.http.pingFilter.enableLogging</span>

</td>
<td>
Determines whether the logging in 'Ping Filter' is enabled or not.
<b>Default value is: false</b>.

</td>
</tr>
<tr>
<td rowspan="4">
MonitoringFilter

</td>
<td>
<span>\<serviceName\>.http.monitoringFilter.isEnabled</span>

</td>
<td>
Determines whether the 'Monitoring Filter' is enabled or not. <b>Default
value is: true</b>.

</td>
</tr>
<tr>
<td>
<span>\<serviceName\>.http.monitoringFilter.className</span>

</td>
<td>
Enables option to replace the monitoring filter. This class must extend
MonitoringFilter created by infra and use the same constructor.

</td>
</tr>
<tr>
<td>
<span>\<serviceName\>.http.monitoringFilter.uniqueUriMonitoringEnabled</span>

</td>
<td>
Enables option to instruct the basic MonitoringFilter to create a
monitoring service for each unique URI. Should only be used for HTTP
server that server a few static uri's. <b>Default value is: false</b>.

</td>
</tr>
<tr>
<td>
<span>\<serviceName\>.http.monitoringFilter.baseUri</span>

</td>
<td>
A list of base Uri's. This list will be matched against the actual uri
being served. If a match is found the base Uri will be used as the
serviceName in monitoring of the services. It is recommended to not use
any RegEx in this context and provide uri prefixes only - you should
define the array like this:

``` {.ini}
<serviceName>.http.httpMethodFilter.baseUri.1=/households
<serviceName>.http.httpMethodFilter.baseUri.2=/devices
<serviceName>.http.httpMethodFilter.baseUri.3=/whatever
.
.
.
```

</td>
</tr>
<tr>
<td rowspan="2">
HttpMethodFilter

</td>
<td>
<span>\<serviceName\>.http.httpMethodFilter.isEnabled</span>

</td>
<td>
Determines whether the 'Http Method Filter' is enabled or not.
<b>Default value is: true</b>.

</td>
</tr>
<tr>
<td>
<span>\<serviceName\>.http.httpMethodFilter.methods</span>

</td>
<td>
list of HTTP methods that are <b>NOT</b> allowed to be used when
accessing the resources - you should define the array like this:

``` {.ini}
<serviceName>.http.httpMethodFilter.methods.1=GET
<serviceName>.http.httpMethodFilter.methods.2=POST
<serviceName>.http.httpMethodFilter.methods.3=PUT
.
.
.
```

</td>
</tr>
<tr>
<td rowspan="2">
RequestValidityFilter

</td>
<td>
<span>\<serviceName\>.http.requestValidityFilter.isEnabled</span>

</td>
<td>
Determines whether the 'Request Validity Filter' is enabled or not.
<b>Default value is: true</b>.

</td>
</tr>
<tr>
<td>
<span>\<serviceName\>.http.requestValidityFilter.maxContentLength</span>

</td>
<td>
maximum content length allowed (enforced by RequestValidityFilter).
<b>Default value is: 100000</b>.

</td>
</tr>
<tr>
<td rowspan="4">
TraceFilter

</td>
<td>
<span>\<serviceName\>.http.traceFilter.isEnabled</span>

</td>
<td>
Determines whether the 'Trace Filter' is enabled or not. <b>Default
value is: false</b>.

</td>
</tr>
<tr>
<td>
<span>\<serviceName\>.http.traceFilter.maxBodyLength</span>

</td>
<td>
maximum body length to be logged when using trace filter. <b>Default
value is: 1024</b>.

</td>
</tr>
<tr>
<td>
<span>\<serviceName\>.http.traceFilter.textContentTypes</span>

</td>
<td>
Text content types list - Specifies the content types of message bodies
to be logged as ascii text when the Trace Filter is enabled and log4j is
configured accordingly. If there is no match between the content types
in the list and the actual content received in a request/response, the
body will be logged according to the default HEX string format. When not
using CCP - you should define the array like this:

``` {.ini}
<serviceName>.http.traceFilter.textContentTypes.1=text/html
<serviceName>.http.traceFilter.textContentTypes.2=text/xml
<serviceName>.http.traceFilter.textContentTypes.3=application/json
.
.
.
```

</td>
</tr>
<tr>
<td>
<span>\<serviceName\>.http.traceFilter.printInHex</span>

</td>
<td>
when set to true binary data will be turned into hex. <b>Default value
is: false</b>.

</td>
</tr>
<tr>
<td rowspan="8">
CrossOriginFilter

</td>
<td>
<span>\<serviceName\>.http.crossOriginFilter.isEnabled</span>

</td>
<td>
Determines whether the 'Cross Origin Filter' is enabled or not.
<b>Default value is: false</b>.

</td>
</tr>
<tr>
<td>
<span>\<serviceName\>.http.crossOriginFilter.allowedOrigins</span>

</td>
<td>
list of origins that are allowed to access the resources. Default value
is '\*', meaning all origins - you should define the array like this:

``` {.ini}
<serviceName>.http.crossOriginFilter.allowedOrigins.1=
<serviceName>.http.crossOriginFilter.allowedOrigins.2=
<serviceName>.crossOriginFilter.allowedOrigins.3=
.
.
.
```

</td>
</tr>
<tr>
<td>
<span>\<serviceName\>.http.crossOriginFilter.allowedMethods</span>

</td>
<td>
list of HTTP methods that are allowed to be used when accessing the
resources - you should define the array like this:

    &#60;serviceName&#62;.http.crossOriginFilter.allowedMethods.1=
    &#60;serviceName&#62;.http.crossOriginFilter.allowedMethods.2=
    &#60;serviceName&#62;.crossOriginFilter.allowedMethods.3=
    .
    .
    .

</td>
</tr>
<tr>
<td>
<span>\<serviceName\>.http.crossOriginFilter.allowedHeaders</span>

</td>
<td>
list of HTTP headers that are allowed to be specified when accessing the
resources - you should define the array like this:

``` {.ini}
<serviceName>.http.crossOriginFilter.allowedHeaders.1=
<serviceName>.http.crossOriginFilter.allowedHeaders.2=
<serviceName>.crossOriginFilter.allowedHeaders.3=
.
.
.
```

</td>
</tr>
<tr>
<td>
<span>\<serviceName\>.http.crossOriginFilter.preflightMaxAge</span>

</td>
<td>
the number of seconds that preflight requests can be cached by the
client

</td>
</tr>
<tr>
<td>
<span>\<serviceName\>.http.crossOriginFilter.allowCredentials</span>

</td>
<td>
indicating if the resource allows requests with credentials

</td>
</tr>
<tr>
<td>
<span>\<serviceName\>.http.crossOriginFilter.exposedHeaders</span>

</td>
<td>
list of HTTP headers that are allowed to be exposed on the client - you
should define the array like this:

``` {.ini}
<serviceName>.http.crossOriginFilter.exposedHeaders.1=
<serviceName>.http.crossOriginFilter.exposedHeaders.2=
<serviceName>.crossOriginFilter.exposedHeaders.3=
.
.
.
```

</td>
</tr>
<tr>
<td>
<span>\<serviceName\>.http.crossOriginFilter.chainPreflight</span>

</td>
<td>
if true preflight requests are chained to their target resource for
normal handling (as an OPTION request). Otherwise the filter will
response to the preflight

</td>
</tr>
</table>
</div>
### HTTPS Support

Use the overloads in the Factory API to pass in the keystore and
truststore path and password.
