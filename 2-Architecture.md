
## Structure :
### The project is a Gradle's project : [gradle](https://gradle.org/)
![](https://github.com/terre-virtuelle/navisu/blob/master/documentation/fr/src/dev/images/gradle.png)
## Architecture :
The core is a client-server architecture : sub-project navisu-server
![](https://github.com/terre-virtuelle/navisu/blob/master/documentation/fr/src/dev/images/dataserver/deploiement_1.png)
The server receive NMEA data from USB, http, ..., parse these data and send on request from client the data in xml format.
![](https://github.com/terre-virtuelle/navisu/blob/master/documentation/fr/src/dev/images/dataServer_3.png)
We use the Vert.x framework : [Vert.x](http://vertx.io/) for multiplexing data and for the different clients and servers.
### Components 
All the application use component-based sofware engineering from C3 framework : [C3](http://c3.capcaval.org/)
 ![](https://github.com/terre-virtuelle/navisu/blob/master/documentation/fr/src/dev/images/component.png)

## Data models : 
The navisu-domain module, contains different data models and parsers for : 
* NMEA data
* Bathymetry
* Charts (GeoTiff, BSB/KAP, S57)
* NetCDF (Grib)
* Devices 
* Geometry
* Gpx
* Ship ...

### Parsers :
A frontal parser distribute the stream of data to different specialized parsers.
* We use [ANTLR](http://www.antlr.org/) and [ANTLRWorks](http://www.antlr3.org/works/)
* All 28 Ais sentences are parsed with the Esi Ais Parser [EsiAisParser](http://sourceforge.net/p/esiaisparser)
* GPSd sentences are parsed [GPSd](http://www.catb.org/gpsd/)
* N2K parser use the project [canboat](https://github.com/canboat/canboat)
* NMEA183 sentences analysed : 
![](https://github.com/terre-virtuelle/navisu/blob/master/documentation/fr/src/dev/images/nmea/nmea.png)
