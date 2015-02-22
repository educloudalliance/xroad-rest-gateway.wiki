This example explains how to configure REST Gateway for a CRUD API. 

### CRUD API

In this example a simple imaginary CRUD API is used for demonstrating the configuration of REST Gateway. The CRUD API has five operations that accept and return JSON:

* list books
  * ``` [GET]  http://www.api.com/bands```
* get book
  * ``` [GET]  http://www.api.com/bands/{bandId}```
* add book
  * ``` [POST]  http://www.api.com/bands```
* update book
  * ``` [PUT]  http://www.api.com/bands/{bandId}```
* delete book
  * ``` [DELETE]  http://www.api.com/bands/{bandId}```

A band object has only two properties: ```id``` and ```name```.

```
{"id":1,"name":"Guns N' Roses"}
```

### Provider Gateway

All the five CRUP API operations must be added to ```WEB-INF/classes/providers.properties``` file.

```
0.id=FI_PILOT.GOV.1019125-0.Demo2Service.getBands.v1
0.url=http://www.api.com/bands/
0.verb=get
1.id=FI_PILOT.GOV.1019125-0.Demo2Service.getBand.v1
1.url=http://www.api.com/bands/
1.verb=get
2.id=FI_PILOT.GOV.1019125-0.Demo2Service.createBand.v1
2.url=http://www.api.com/bands/
2.verb=post
2.contenttype=application/json
3.id=FI_PILOT.GOV.1019125-0.Demo2Service.updateBand.v1
3.url=http://www.api.com/bands/
3.verb=put
3.contenttype=application/json
4.id=FI_PILOT.GOV.1019125-0.Demo2Service.deleteBand.v1
4.url=http://www.api.com/bands/
4.verb=delete
```