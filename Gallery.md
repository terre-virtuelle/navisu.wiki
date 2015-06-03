![](https://github.com/terre-virtuelle/navisu/blob/master/documentation/fr/src/dev/images/leMinou.png)
## Structure :
The project is composed with Gradle and sub-projects Gradle
![](https://github.com/terre-virtuelle/navisu/blob/master/documentation/fr/src/dev/images/gradle.png)
## Architecture :
The core is a client-server architecture : sub-project navisu-server
![](https://github.com/terre-virtuelle/navisu/blob/master/documentation/fr/src/dev/images/dataserver/deploiement_1.png)
The server receive NMEA data from USB, http, ..., parse these data and send on request from client the data in xml format.
![](https://github.com/terre-virtuelle/navisu/blob/master/documentation/fr/src/dev/images/dataServer_3.png)
## Models : the navisu-model contains differents data model and parsers for NMEA data.
Bathymetry, charts, currents, devices, geometry, gpx,nmea, ship, ...
## Parsers :
NMEA183 sentences analysed : 
![](https://github.com/terre-virtuelle/navisu/blob/master/documentation/fr/src/dev/images/nmea/nmea.png)