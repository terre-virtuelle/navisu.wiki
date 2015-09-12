### Requirements : 
* A 3D video card with updated drivers is necessary.
NaVisu use the WordlWind API from NASA [WWJ](http://worldwind.arc.nasa.gov/java/).
Video card compatibility may be test here : [Compatibility](http://www.worldwindcentral.com/wiki/Video_Card_Compatibility) 
* It currently develop on : Windows 7, 8, and Linux Ubuntu
* Java 8 (jdk)
* We use the IDE NetBeans, IntelliJ IDEA and Eclipse, with Gradle plugin
* Install Gradle and field out Gradle directory in your IDE
* **Only for Linux** you must install Gdal library : [gdal](http://gdal.gloobe.org/install.html)

### Installation :
* Clone the project
* Select the sub-project navisu-launcher
* run

### User's parameters :
* If you have a lot of charts S57 format, field out s57ChartsDir field of 

navisu-launcher/properties/user.properties

s57ChartsDir=_"My chart's directory"_

### Caches properties :
* Check navisu-launcher/properties/caches.properties is clean : 

Grib=

Magnetic=

S57=

Gpx=

KML=

dataDir=

BSB/KAP=


### Data :
* A lot of free data, are in the navisu-launcher/data directory

### Documentation
* [Technical documentation](https://github.com/terre-virtuelle/navisu/tree/master/documentation/fr/pdf)