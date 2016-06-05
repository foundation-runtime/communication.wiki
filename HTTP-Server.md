API
---

The API currently provides easy to use wrap over an
embedded [http://www.eclipse.org/jetty/ Jetty
server](http://www.eclipse.org/jetty/ Jetty server "wikilink"). We
currently support bseoth latest Jetty 9 and latest Jetty 8.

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

Foundation-runtime communication brings a set of filters with the HTTP server:

-   **HTTP Method Filter**: Rejects the request with "Method Not
    Allowed" (405) HTTP status, if the client is trying to access the
    server on a not allowed method.
-   **Availability Filter**: Rejects the request with "Server Busy"
    (503) HTTP status, if there is no available thread to handle it.
-   **FlowContext Filter**: Set the request's flow context to the value
    of the FLOW\_CONTEXT HTTP header, if available, in order to trace
    request across CAB servers. If it is not supplied by the client, the
    filter will create a new FlowContext.
-   **Ping Filter**: If the request contains the 'NDS-Proxy-Ping' header (you can use another header name as needed - see configuration section),
    return 200 without actually processing the request. Good for
    heartbeats, etc.
    You can disable the PingFilter and in that case a PingServlet is registerd for the /probe uri which will response with 200 OK without any header set.

-   **Monitoring Filter**: A filter that wraps calls to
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
<th width="750">
Description

</th>
</tr>
<tr>
<td>
<span>&lt;serviceName&gt;.http.isBlockingChannelConnector</span>

</td>
<td>
Determins whether BlockingChannelConnector should be used. Useful for
few busy connections on the server.
<a class="externallink" href="http://wiki.eclipse.org/Jetty/Reference/Jetty_Architecture" rel="nofollow" title="http://wiki.eclipse.org/Jetty/Reference/Jetty_Architecture">See
here for more info</a> <b>Default value is: false</b>.

</td>
</tr>
<tr>
<td>
<span>&lt;serviceName&gt;.http.host</span>

</td>
<td>
http server host - useful when binding with specific NIC or for VIP
support. <b>Default value is: local ip address</b>.

</td>
</tr>
<tr>
<td>
<span>&lt;serviceName&gt;.http.port</span>

</td>
<td>
http server port. <b>Default value is: 8080</b>.

</td>
</tr>

<tr>
<td>
<span>&lt;serviceName&gt;.https.host</span>

</td>
<td>
https server host - useful when binding with specific NIC or for VIP
support. <b>Default value is: local ip address</b>.

</td>
</tr>
<tr>
<td>
<span>&lt;serviceName&gt;.https.port</span>

</td>
<td>
http server port. <b>Default value is: 8090</b>.

</td>
</tr>
<tr>
<td>
<span>&lt;serviceName&gt;.https.useHttpsOnly</span>

</td>
<td>
when set to true and https data is set, server will only expose https interface. <b>Default value is: false</b>.

</td>
</tr>
<tr>
<td>
<span>&lt;serviceName&gt;.http.minThreads</span>

</td>
<td>
minimal number of http server worker threads. <b>Default value is:
100</b>.

</td>
</tr>
<tr>
<td>
<span>&lt;serviceName&gt;.http.maxThreads</span>

</td>
<td>
maximum number of http server worker threads. <b>Default value is:
1000</b>.

</td>
</tr>
<tr>
<td>
<span>&lt;serviceName&gt;.http.connectionIdleTime</span>

</td>
<td>
idle time (in millis) after which the connection will be closed.
<b>Default value is: 300000</b>.

</td>
</tr>
<tr>
<td>
<span>&lt;serviceName&gt;.http.serviceDescription</span>

</td>
<td>
A description of the service used for monitoring purposes.

</td>
</tr>
<tr>
<td>
<span>&lt;serviceName&gt;.http.requestHeaderSize</span>

</td>
<td>
The max header size allowed for incoming requests. <b>Default value is:
6144 (6K)</b>.

</td>
</tr>
<tr>
<td>
<span>&lt;serviceName&gt;.http.numberOfAcceptors</span>

</td>
<td>
description="the number of acceptors (listener threads) that handle the
server. It is advised not to set more than twice the number of cores.
<b>Default value is: 1</b>.

</td>
</tr>
<tr>
<td>
<span>&lt;serviceName&gt;.http.acceptQueueSize</span>

</td>
<td>
The TCP layer Socket backlog. Used when writes are faster than reads.
<b>Default value is: 0</b>.
</td>
</tr>
<tr>
<td>
<span>&lt;serviceName&gt;.http.sessionManagerEnabled</span>
</td>
<td>
Determines whether the server should enable a session manager.<b>Default value is: false</b>.
</td>
</tr>
<tr>
<td>
<span>&lt;serviceName&gt;.http.multiPartEnabled</span>
</td>
<td>
Set to true to add multi part config element to your servlets on this server.<b>Default value is: false</b>.
</td>
</tr>
<tr>
<td>
<span>&lt;serviceName&gt;.http.serviceDirectory.isEnabled</span>
</td>
<td>
Set to true if you want the client to work with a Service Directory. If you have a server that meets the API published by the sd-api lib, you can enable it here. You can set host and port using Configuration, see service.sd.host and service.sd.port below. <a href="https://github.com/foundation-runtime/service-directory/wiki" title="SD Wiki">More info on sd-api</a>.<b>Default value is: false</b>.
</td>
</tr>
<tr>
<td>service.sd.host</td>
<td>Set the host for a service directory server that implements the sd-api</td>
</tr>
<tr>
<td>service.sd.port</td>
<td>Set the port for a service directory server that implements the sd-api</td>
</tr>
</table>
</div>
### Filter Configuration

Foundation communication provides a set of filters to the HTTP server.
Following are the filter configurations:


<style>
[id=FilterConfiguration] th:nth-of-type(2) {
    width:10%;
}

</style>

<table id="FilterConfiguration" border="1" cellpadding="3" style="width: 200px">
<tr>
<th width="10">
Filter
</th>
<th width="10">
Key</th>
<th >
Description</th>
</tr>
<tr>
<td>
AvailabilityFilter

</td>
<td>
<span>&lt;serviceName&gt;.http.availabilityFilter.isEnabled</span>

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
<span>&lt;serviceName&gt;.http.flowContextFilter.isEnabled</span>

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
<span>&lt;serviceName&gt;.http.pingFilter.isEnabled</span>

</td>
<td>
Determines whether the 'Ping Filter' is enabled or not. <b>Default value
is: true</b>. When the filter is disabled a PingServlet is automatically registered for the '/probe' uri which will respond with 200 OK without any header set on request.

</td>
</tr>
<tr>
<td>
<span>&lt;serviceName&gt;.http.pingFilter.enableLogging</span>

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
<span>&lt;serviceName&gt;.http.monitoringFilter.isEnabled</span>

</td>
<td>
Determines whether the 'Monitoring Filter' is enabled or not. <b>Default
value is: true</b>.

</td>
</tr>
<tr>
<td>
<span>&lt;serviceName&gt;.http.monitoringFilter.className</span>

</td>
<td>
Enables option to replace the monitoring filter. This class must extend
MonitoringFilter created by infra and use the same constructor.

</td>
</tr>
<tr>
<td>
<span>&lt;serviceName&gt;.http.monitoringFilter.uniqueUriMonitoringEnabled</span>

</td>
<td>
Enables option to instruct the basic MonitoringFilter to create a
monitoring service for each unique URI. Should only be used for HTTP
server that server a few static uri's. <b>Default value is: false</b>.

</td>
</tr>
<tr>
<td>
<span>&lt;serviceName&gt;.http.monitoringFilter.baseUri</span>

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
<span>&lt;serviceName&gt;.http.httpMethodFilter.isEnabled</span>

</td>
<td>
Determines whether the 'Http Method Filter' is enabled or not.
<b>Default value is: true</b>.

</td>
</tr>
<tr>
<td>
<span>&lt;serviceName&gt;.http.httpMethodFilter.methods</span>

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
<span>&lt;serviceName&gt;.http.requestValidityFilter.isEnabled</span>

</td>
<td>
Determines whether the 'Request Validity Filter' is enabled or not.
<b>Default value is: true</b>.

</td>
</tr>
<tr>
<td>
<span>&lt;serviceName&gt;.http.requestValidityFilter.maxContentLength</span>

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
<span>&lt;serviceName&gt;.http.traceFilter.isEnabled</span>

</td>
<td>
Determines whether the 'Trace Filter' is enabled or not. <b>Default
value is: false</b>.

</td>
</tr>
<tr>
<td>
<span>&lt;serviceName&gt;.http.traceFilter.maxBodyLength</span>

</td>
<td>
maximum body length to be logged when using trace filter. <b>Default
value is: 1024</b>.

</td>
</tr>
<tr>
<td>
<span>&lt;serviceName&gt;.http.traceFilter.textContentTypes</span>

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
<span>&lt;serviceName&gt;.http.traceFilter.printInHex</span>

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
<span>&lt;serviceName&gt;.http.crossOriginFilter.isEnabled</span>

</td>
<td>
Determines whether the 'Cross Origin Filter' is enabled or not.
<b>Default value is: false</b>.

</td>
</tr>
<tr>
<td>
<span>&lt;serviceName&gt;.http.crossOriginFilter.allowedOrigins</span>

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
<span>&lt;serviceName&gt;.http.crossOriginFilter.allowedMethods</span>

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
<span>&lt;serviceName&gt;.http.crossOriginFilter.allowedHeaders</span>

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
<span>&lt;serviceName&gt;.http.crossOriginFilter.preflightMaxAge</span>

</td>
<td>
the number of seconds that preflight requests can be cached by the
client

</td>
</tr>
<tr>
<td>
<span>&lt;serviceName&gt;.http.crossOriginFilter.allowCredentials</span>

</td>
<td>
indicating if the resource allows requests with credentials

</td>
</tr>
<tr>
<td>
<span>&lt;serviceName&gt;.http.crossOriginFilter.exposedHeaders</span>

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
<span>&lt;serviceName&gt;.http.crossOriginFilter.chainPreflight</span>

</td>
<td>
if true preflight requests are chained to their target resource for
normal handling (as an OPTION request). Otherwise the filter will
response to the preflight

</td>
</tr>
</table>

### HTTPS Support

Use the overloads in the Factory API to pass in the keystore and
truststore path and password.