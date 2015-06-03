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
-- NMEA183 sentences analysed : 
![](https://github.com/terre-virtuelle/navisu/blob/master/documentation/fr/src/dev/images/nmea/nmea.png)

-- All 28 Ais sentences are parsed with teh Esi Ais Parser [GPSd](http://sourceforge.net/p/esiaisparser)/wiki/ESI%20AIS%20Parser%20License/
-- GPSd sentences are parsed [GPSd](http://www.catb.org/gpsd/)
-- N2K parser use the project [canboat](https://github.com/canboat/canboat)