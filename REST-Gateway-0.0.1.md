This is the very first version of REST Gateway component that sits between X-Road security server and a REST service. The component includes the following features:

* Provider Gateway : access REST services (JSON, XML) via WSDL-defined X-Road services
  * only HTTP GET supported
  * WSDL must be created manually
* REST response can be wrapped in SOAP body or SOAP attachment
* Automatic conversion from JSON to XML
* New REST services can be added through configuration - no coding needed
* X-Road SOAP-headers are passed via HTTP headers

### Software Requirements

* Java 6 or later
* Tomcat 6 or later

### Installation

* Download the ```rest-gateway-0.0.1.war``` file.
* Rename the file to ```RESTGateway.war```.
* Copy the file ```tomcat.home/webapps``` folder.
* Start/restart Tomcat. The application is now accessible at:

```
http://localhost:8080/RESTGateway/Provider
```

The WSDL description is accessible at:

```
http://localhost:8080/RESTGateway/Provider?wsdl
```

### Configuration

REST services are configured through ```WEB-INF/classes/providers.properties``` configuration file. Each service has 13 properties of which 2 two are mandatory. Each property must be prefixed with the number of the service, e.g. ```0.id```, ```0.url```. The numbering starts from zero.

<table>
          <tbody>
            <tr>
              <th>Property</th>
              <th>Required</th>
              <th>Default</th>
              <th>Description</th>
            </tr>
            <tr>
              <td>id</td>
              <td>&#42;</td>
              <td>-</td>
              <td>Identifier of the X-Road service : instance.memberClass.membedId.subsystem.service.version</td>
            </tr>
            <tr>
              <td>url</td>
              <td>*</td>
              <td>-</td>
              <td>URL of the REST service.</td>
            </tr>
            <tr>
              <td>verb</td>
              <td></td>
              <td>GET</td>
              <td>HTTP verb that's used in the service call. Only GET is currently supported.</td>
            </tr>
            <tr>
              <td>contenttype</td>
              <td></td>
              <td>Not used</td>
              <td>Content-type HTTP header that's used in the service call.</td>
            </tr>
            <tr>
              <td>accept</td>
              <td></td>
              <td>Not used</td>
              <td>Accept HTTP header that's used in the service call.</td>
            </tr>
            <tr>
              <td>objecttag</td>
              <td></td>
              <td>result</td>
              <td>Wrapped element for a single JSON object.</td>
            </tr>
            <tr>
              <td>arraytag</td>
              <td></td>
              <td>results</td>
              <td>Wrapped element for a JSON array.</td>
            </tr>
            <tr>
              <td>response.convert</td>
              <td></td>
              <td>true</td>
              <td>Is REST response converted from JSON to XML. If REST response is already XML, must be set to false.</td>
            </tr>
            <tr>
              <td>response.attachment</td>
              <td></td>
              <td>false</td>
              <td>Return REST response as SOAP attachment.</td>
            </tr>
            <tr>
              <td>request.xrdheaders</td>
              <td></td>
              <td>true</td>
              <td>Pass X-Road SOAP headers to REST service via HTTP headers.</td>
            </tr>
            <tr>
              <td>namespace.deserialize</td>
              <td></td>
              <td>-</td>
              <td>Namespace that's used for deserializing incoming SOAP requests. If not defined, default value from rest-gateway.properties is used.</td>
            </tr>
            <tr>
              <td>namespace.serialize</td>
              <td></td>
              <td>-</td>
              <td>Namespace that's used for serializing outgoing SOAP responses. If not defined, default value from rest-gateway.properties is used.</td>
            </tr>
            <tr>
              <td>namespace.prefix.serialize</td>
              <td></td>
              <td>-</td>
              <td>Namespace prefix that's used for serializing outgoing SOAP responses. If not defined, default value from rest-gateway.properties is used.</td>
            </tr>
</tbody>
</table>

### Usage

REST Gateway 0.0.1 is shipped with configuration that includes ready-to-use 5 REST services.