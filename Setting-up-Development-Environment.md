This document describes how a developer's workstation can be setup.

### Software Requirements

* Linux or Windows
* Java 7
* Tomcat 6 or 7 or 8
* Maven 3.x

### Getting the code

There are several of ways to get code, e.g. download it as a [zip](https://github.com/educloudalliance/xroad-rest-gateway/archive/master.zip) file or clone the git repository.

```
git clone https://github.com/educloudalliance/xroad-rest-gateway.git
```

The code is located in the ```src``` folder.

### Building the code

XRd4J uses maven as the build management tool. In order to build the whole project and generate the war  file (rest-gateway-x.x.x-SNAPSHOT.war), you must run the maven command below from the ```src``` directory.

```
mvn clean install
```

Running the above maven command generates the war file under the directory presented below:

```
src/target/rest-gateway-x.x.x-SNAPSHOT.war
```
### IDE Setup

The project can be imported into different IDEs, but currently this section covers only Netbeans. However, some modifications are required regardless of the IDE that's being used.

#### Netbeans

Opening the project in Netbeans.

* File -> Open Project -> path of the src folder -> Click Open Project button