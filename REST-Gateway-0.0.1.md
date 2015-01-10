This is the very first version of REST Gateway component that sits between X-Road security server and a REST service. The component implements X-Road v6 [SOAP profile](https://confluence.csc.fi/download/attachments/47580926/xroad_profile_of_soap_messages_0%205.pdf?version=1&modificationDate=1415865090158&api=v2) and is tested with X-Road v6 pre-beta. The component includes the following features:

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

REST Gateway 0.0.1 is shipped with configuration that includes 6 ready-to-use REST services. All the services must be called using HTTP POST and Content-Type must be set to ```text/xml```. [REST Client plugin](https://addons.mozilla.org/fi/firefox/addon/restclient/) for Firefox can be used for testing purposes.

#### REST API for City of Helsinki Service Map - List of Organizations

API documentation: http://www.hel.fi/palvelukarttaws/rest/ver2_en.html

Configuration:
```
0.id=FI_PILOT.GOV.1019125-0.Demo2Service.getOrganizationList.v1
0.url=http://www.hel.fi/palvelukarttaws/rest/v2/organization/
```
Service request:
```
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/" xmlns:id="http://x-road.eu/xsd/identifiers" xmlns:sdsb="http://x-road.eu/xsd/sdsb.xsd">
    <SOAP-ENV:Header>
        <sdsb:client id:objectType="SUBSYSTEM">
            <id:sdsbInstance>FI_PILOT</id:sdsbInstance>
            <id:memberClass>GOV</id:memberClass>
            <id:memberCode>0245437-2</id:memberCode>
            <id:subsystemCode>ConsumerService</id:subsystemCode>
        </sdsb:client>
        <sdsb:service id:objectType="SERVICE">
            <id:sdsbInstance>FI_PILOT</id:sdsbInstance>
            <id:memberClass>GOV</id:memberClass>
            <id:memberCode>1019125-0</id:memberCode>
            <id:subsystemCode>Demo2Service</id:subsystemCode>
            <id:serviceCode>getOrganizationList</id:serviceCode>
            <id:serviceVersion>v1</id:serviceVersion>
        </sdsb:service>
        <sdsb:userId>test</sdsb:userId>
        <sdsb:id>0ba036ea-d612-4e74-bf73-59a6f15627c8</sdsb:id>
    </SOAP-ENV:Header>
    <SOAP-ENV:Body>
        <test:getOrganizationList xmlns:test="http://vrk-test.x-road.fi/producer">
            <test:request/>
        </test:getOrganizationList>
    </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```
API response URL: http://www.hel.fi/palvelukarttaws/rest/v2/organization/

REST Gateway response:
```

<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/" xmlns:id="http://x-road.eu/xsd/identifiers" xmlns:sdsb="http://x-road.eu/xsd/sdsb.xsd">
    <SOAP-ENV:Header>
        <sdsb:client id:objectType="SUBSYSTEM">
            <id:sdsbInstance>FI_PILOT</id:sdsbInstance>
            <id:memberClass>GOV</id:memberClass>
            <id:memberCode>0245437-2</id:memberCode>
            <id:subsystemCode>ConsumerService</id:subsystemCode>
        </sdsb:client>
        <sdsb:service id:objectType="SERVICE">
            <id:sdsbInstance>FI_PILOT</id:sdsbInstance>
            <id:memberClass>GOV</id:memberClass>
            <id:memberCode>1019125-0</id:memberCode>
            <id:subsystemCode>Demo2Service</id:subsystemCode>
            <id:serviceCode>getOrganizationList</id:serviceCode>
            <id:serviceVersion>v1</id:serviceVersion>
        </sdsb:service>
        <sdsb:userId>test</sdsb:userId>
        <sdsb:id>0ba036ea-d612-4e74-bf73-59a6f15627c8</sdsb:id>
    </SOAP-ENV:Header>
    <SOAP-ENV:Body>
        <ts1:getOrganizationListResponse xmlns:ts1="http://vrk-test.x-road.fi/producer">
            <ts1:request/>
            <ts1:response>
                <ts1:results>
                    <ts1:result>
                        <ts1:id>49</ts1:id>
                        <ts1:name_en>City of Espoo</ts1:name_en>
                        <ts1:name_sv>Esbo stad</ts1:name_sv>
                        <ts1:data_source_url>www.espoo.fi</ts1:data_source_url>
                        <ts1:name_fi>Espoon kaupunki</ts1:name_fi>
                    </ts1:result>
                    <ts1:result>
                        <ts1:id>91</ts1:id>
                        <ts1:name_en>City of Helsinki</ts1:name_en>
                        <ts1:name_sv>Helsingfors stad</ts1:name_sv>
                        <ts1:data_source_url>www.hel.fi</ts1:data_source_url>
                        <ts1:name_fi>Helsingin kaupunki</ts1:name_fi>
                    </ts1:result>
                    <ts1:result>
                        <ts1:id>92</ts1:id>
                        <ts1:name_en>City of Vantaa</ts1:name_en>
                        <ts1:name_sv>Vanda stad</ts1:name_sv>
                        <ts1:data_source_url>www.vantaa.fi</ts1:data_source_url>
                        <ts1:name_fi>Vantaan kaupunki</ts1:name_fi>
                    </ts1:result>
                    <ts1:result>
                        <ts1:id>235</ts1:id>
                        <ts1:name_en>City of Kauniainen</ts1:name_en>
                        <ts1:name_sv>Grankulla stad</ts1:name_sv>
                        <ts1:data_source_url>www.kauniainen.fi</ts1:data_source_url>
                        <ts1:name_fi>Kauniaisten kaupunki</ts1:name_fi>
                    </ts1:result>
                    <ts1:result>
                        <ts1:id>1000</ts1:id>
                        <ts1:name_en>State IT Service Centre, Suomi.fi editorial team</ts1:name_en>
                        <ts1:name_sv>Statens IT-servicecentral, Suomi.fi-redaktionen</ts1:name_sv>
                        <ts1:data_source_url>www.suomi.fi</ts1:data_source_url>
                        <ts1:name_fi>Valtion IT-palvelukeskus, Suomi.fi-toimitus</ts1:name_fi>
                    </ts1:result>
                    <ts1:result>
                        <ts1:id>1001</ts1:id>
                        <ts1:name_en>HUS Hospital District</ts1:name_en>
                        <ts1:name_sv>Samkommunen HNS</ts1:name_sv>
                        <ts1:data_source_url>www.hus.fi</ts1:data_source_url>
                        <ts1:name_fi>HUS-kuntayhtymä</ts1:name_fi>
                    </ts1:result>
                    <ts1:result>
                        <ts1:id>1002</ts1:id>
                        <ts1:name_en>Helsinki Marketing Ltd</ts1:name_en>
                        <ts1:name_sv>Helsinki Marketing Ltd</ts1:name_sv>
                        <ts1:data_source_url>www.visithelsinki.fi</ts1:data_source_url>
                        <ts1:name_fi>Helsingin markkinointi Oy</ts1:name_fi>
                    </ts1:result>
                    <ts1:result>
                        <ts1:id>1004</ts1:id>
                        <ts1:name_en>Helsinki Region Environmental Services Authority HSY</ts1:name_en>
                        <ts1:name_sv>Helsingforsregionens miljötjänster HRM</ts1:name_sv>
                        <ts1:data_source_url>www.hsy.fi</ts1:data_source_url>
                        <ts1:name_fi>Helsingin seudun ympäristöpalvelut HSY</ts1:name_fi>
                    </ts1:result>
                    <ts1:result>
                        <ts1:id>1005</ts1:id>
                        <ts1:name_en>Service Map editorial team</ts1:name_en>
                        <ts1:name_sv>Servicekartans redaktion</ts1:name_sv>
                        <ts1:data_source_url>www.hel.fi/palvelukartta</ts1:data_source_url>
                        <ts1:name_fi>Palvelukartan toimitus</ts1:name_fi>
                    </ts1:result>
                    <ts1:result>
                        <ts1:id>1007</ts1:id>
                        <ts1:name_en>JLY - Finnish Solid Waste Association</ts1:name_en>
                        <ts1:name_sv>JLY - Avfallsverksföreningen rf</ts1:name_sv>
                        <ts1:data_source_url>www.jly.fi</ts1:data_source_url>
                        <ts1:name_fi>JLY Jätelaitosyhdistys ry</ts1:name_fi>
                    </ts1:result>
                    <ts1:result>
                        <ts1:id>1008</ts1:id>
                        <ts1:name_en>The Norwegian Electric Vehicle Association</ts1:name_en>
                        <ts1:name_sv>Norsk Elbilforening</ts1:name_sv>
                        <ts1:data_source_url>NOBIL.no</ts1:data_source_url>
                        <ts1:name_fi>Norsk Elbilforening, sähköautojen latauspisteet</ts1:name_fi>
                    </ts1:result>
                    <ts1:result>
                        <ts1:id>1009</ts1:id>
                        <ts1:name_en>External service point register user society</ts1:name_en>
                        <ts1:name_sv>Gemenskapen bakom externa serviceregister</ts1:name_sv>
                        <ts1:data_source_url>asiointi.hel.fi/tprulkoinen</ts1:data_source_url>
                        <ts1:name_fi>Ulkoisen toimipisterekisterin käyttäjäyhteisö</ts1:name_fi>
                    </ts1:result>
                    <ts1:result>
                        <ts1:id>1010</ts1:id>
                        <ts1:name_en>University of Jyväskylä, LIPAS Liikuntapaikat.fi</ts1:name_en>
                        <ts1:name_sv>Jyväskylä universitet, LIPAS Liikuntapaikat.fi</ts1:name_sv>
                        <ts1:data_source_url>www.liikuntapaikat.fi</ts1:data_source_url>
                        <ts1:name_fi>Jyväskylän yliopisto, LIPAS Liikuntapaikat.fi</ts1:name_fi>
                    </ts1:result>
                </ts1:results>
            </ts1:response>
        </ts1:getOrganizationListResponse>
    </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```

#### REST API for City of Helsinki Service Map - Single Organization

API documentation: http://www.hel.fi/palvelukarttaws/rest/ver2_en.html

Configuration:
```
1.id=FI_PILOT.GOV.1019125-0.Demo2Service.getOrganization.v1
1.url=http://www.hel.fi/palvelukarttaws/rest/v2/organization/
```
Service request:
```
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/" xmlns:id="http://x-road.eu/xsd/identifiers" xmlns:sdsb="http://x-road.eu/xsd/sdsb.xsd">
    <SOAP-ENV:Header>
        <sdsb:client id:objectType="SUBSYSTEM">
            <id:sdsbInstance>FI_PILOT</id:sdsbInstance>
            <id:memberClass>GOV</id:memberClass>
            <id:memberCode>0245437-2</id:memberCode>
            <id:subsystemCode>ConsumerService</id:subsystemCode>
        </sdsb:client>
        <sdsb:service id:objectType="SERVICE">
            <id:sdsbInstance>FI_PILOT</id:sdsbInstance>
            <id:memberClass>GOV</id:memberClass>
            <id:memberCode>1019125-0</id:memberCode>
            <id:subsystemCode>Demo2Service</id:subsystemCode>
            <id:serviceCode>getOrganization</id:serviceCode>
            <id:serviceVersion>v1</id:serviceVersion>
        </sdsb:service>
        <sdsb:userId>test</sdsb:userId>
        <sdsb:id>0ba036ea-d612-4e74-bf73-59a6f15627c8</sdsb:id>
    </SOAP-ENV:Header>
    <SOAP-ENV:Body>
        <test:getOrganization xmlns:test="http://vrk-test.x-road.fi/producer">
            <test:request>
                <resourceId>49</resourceId>
            </test:request>
        </test:getOrganization>
    </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```

API response URL: http://www.hel.fi/palvelukarttaws/rest/v2/organization/49

REST Gateway response:
```

```

#### Open Weather Map

API documentation: http://openweathermap.org/current

Configuration:
```
2.id=FI_PILOT.GOV.1019125-0.Demo2Service.getWeather.v1
2.url=http://api.openweathermap.org/data/2.5/weather?mode=xml
2.response.convert=false
```
Service request:
```
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/" xmlns:id="http://x-road.eu/xsd/identifiers" xmlns:sdsb="http://x-road.eu/xsd/sdsb.xsd">
    <SOAP-ENV:Header>
        <sdsb:client id:objectType="SUBSYSTEM">
            <id:sdsbInstance>FI_PILOT</id:sdsbInstance>
            <id:memberClass>GOV</id:memberClass>
            <id:memberCode>0245437-2</id:memberCode>
            <id:subsystemCode>ConsumerService</id:subsystemCode>
        </sdsb:client>
        <sdsb:service id:objectType="SERVICE">
            <id:sdsbInstance>FI_PILOT</id:sdsbInstance>
            <id:memberClass>GOV</id:memberClass>
            <id:memberCode>1019125-0</id:memberCode>
            <id:subsystemCode>Demo2Service</id:subsystemCode>
            <id:serviceCode>getWeather</id:serviceCode>
            <id:serviceVersion>v1</id:serviceVersion>
        </sdsb:service>
        <sdsb:userId>test</sdsb:userId>
        <sdsb:id>0ba036ea-d612-4e74-bf73-59a6f15627c8</sdsb:id>
    </SOAP-ENV:Header>
    <SOAP-ENV:Body>
        <test:getWeather xmlns:test="http://vrk-test.x-road.fi/producer">
            <test:request>
                <test:q>Helsinki</test:q>
            </test:request>
        </test:getWeather>
    </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```

API response URL: http://api.openweathermap.org/data/2.5/weather?mode=xml&q=Helsinki

#### Finnish Patent and Registration Office - Business Information Search

API documentation: http://avoindata.prh.fi/ytj_en.html

Configuration:
```
3.id=FI_PILOT.GOV.1019125-0.Demo2Service.searchCompany.v1
3.url=http://avoindata.prh.fi/bis/v1
3.objecttag=responseData
```
Service request:
```
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/" xmlns:id="http://x-road.eu/xsd/identifiers" xmlns:sdsb="http://x-road.eu/xsd/sdsb.xsd">
    <SOAP-ENV:Header>
        <sdsb:client id:objectType="SUBSYSTEM">
            <id:sdsbInstance>FI_PILOT</id:sdsbInstance>
            <id:memberClass>GOV</id:memberClass>
            <id:memberCode>0245437-2</id:memberCode>
            <id:subsystemCode>ConsumerService</id:subsystemCode>
        </sdsb:client>
        <sdsb:service id:objectType="SERVICE">
            <id:sdsbInstance>FI_PILOT</id:sdsbInstance>
            <id:memberClass>GOV</id:memberClass>
            <id:memberCode>1019125-0</id:memberCode>
            <id:subsystemCode>Demo2Service</id:subsystemCode>
            <id:serviceCode>searchCompany</id:serviceCode>
            <id:serviceVersion>v1</id:serviceVersion>
        </sdsb:service>
        <sdsb:userId>test</sdsb:userId>
        <sdsb:id>0ba036ea-d612-4e74-bf73-59a6f15627c8</sdsb:id>
    </SOAP-ENV:Header>
    <SOAP-ENV:Body>
        <test:searchCompany xmlns:test="http://vrk-test.x-road.fi/producer">
            <test:request>
                <totalResults>false</totalResults>
                <maxResults>10</maxResults>
                <resultsFrom>0</resultsFrom>
                <name>asunto</name>
                <companyRegistrationFrom>2014-02-28</companyRegistrationFrom>
            </test:request>
        </test:searchCompany>
    </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```

API results URL: http://avoindata.prh.fi/bis/v1?totalResults=false&maxResults=10&resultsFrom=0&name=asunto&companyRegistrationFrom=2014-02-28

#### Finnish Patent and Registration Office - Get Company

API documentation: http://avoindata.prh.fi/ytj_en.html

Configuration:
```
4.id=FI_PILOT.GOV.1019125-0.Demo2Service.getCompany.v1
4.url=http://avoindata.prh.fi/bis/v1
4.objecttag=responseData
```
Service request:
```
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/" xmlns:id="http://x-road.eu/xsd/identifiers" xmlns:sdsb="http://x-road.eu/xsd/sdsb.xsd">
    <SOAP-ENV:Header>
        <sdsb:client id:objectType="SUBSYSTEM">
            <id:sdsbInstance>FI_PILOT</id:sdsbInstance>
            <id:memberClass>GOV</id:memberClass>
            <id:memberCode>0245437-2</id:memberCode>
            <id:subsystemCode>ConsumerService</id:subsystemCode>
        </sdsb:client>
        <sdsb:service id:objectType="SERVICE">
            <id:sdsbInstance>FI_PILOT</id:sdsbInstance>
            <id:memberClass>GOV</id:memberClass>
            <id:memberCode>1019125-0</id:memberCode>
            <id:subsystemCode>Demo2Service</id:subsystemCode>
            <id:serviceCode>getCompany</id:serviceCode>
            <id:serviceVersion>v1</id:serviceVersion>
        </sdsb:service>
        <sdsb:userId>test</sdsb:userId>
        <sdsb:id>0ba036ea-d612-4e74-bf73-59a6f15627c8</sdsb:id>
    </SOAP-ENV:Header>
    <SOAP-ENV:Body>
        <test:getCompany xmlns:test="http://vrk-test.x-road.fi/producer">
            <test:request>
                <resourceId>2663307-6</resourceId>
            </test:request>
        </test:getCompany>
    </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```

API response URL: http://avoindata.prh.fi/bis/v1/2663307-6

#### Finto : Finnish Thesaurus and Ontology Service - Search

API documentation: http://api.finto.fi/

Configuration:
```
5.id=FI_PILOT.GOV.1019125-0.Demo2Service.fintoService.v1
5.url=http://api.finto.fi/rest/v1/search
5.response.convert=false
5.response.attachment=true
```
Service request:
```
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/" xmlns:id="http://x-road.eu/xsd/identifiers" xmlns:sdsb="http://x-road.eu/xsd/sdsb.xsd">
    <SOAP-ENV:Header>
        <sdsb:client id:objectType="SUBSYSTEM">
            <id:sdsbInstance>FI_PILOT</id:sdsbInstance>
            <id:memberClass>GOV</id:memberClass>
            <id:memberCode>0245437-2</id:memberCode>
            <id:subsystemCode>ConsumerService</id:subsystemCode>
        </sdsb:client>
        <sdsb:service id:objectType="SERVICE">
            <id:sdsbInstance>FI_PILOT</id:sdsbInstance>
            <id:memberClass>GOV</id:memberClass>
            <id:memberCode>1019125-0</id:memberCode>
            <id:subsystemCode>Demo2Service</id:subsystemCode>
            <id:serviceCode>fintoService</id:serviceCode>
            <id:serviceVersion>v1</id:serviceVersion>
        </sdsb:service>
        <sdsb:userId>test</sdsb:userId>
        <sdsb:id>0ba036ea-d612-4e74-bf73-59a6f15627c8</sdsb:id>
    </SOAP-ENV:Header>
    <SOAP-ENV:Body>
        <test:fintoService xmlns:test="http://vrk-test.x-road.fi/producer">
            <test:request>
                <test:query>cat</test:query>
                <test:lang>en</test:lang>
            </test:request>
        </test:fintoService>
    </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```

API response URL: http://api.finto.fi/rest/v1/search?query=cat&lang=en