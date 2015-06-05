
The navisu-domain module, contains different data model and parsers for :

    NMEA data
    Bathymetry
    Charts (GeoTiff, BSB/KAP, S57)
    NetCDF (Grib)
    Devices
    Geometry
    Gpx
    Ship ...

Parsers :

A frontal parser distribute the stream of data to different specialized parsers.

    We use ANTLR and ANTLRWorks
    All 28 Ais sentences are parsed with the Esi Ais Parser EsiAisParser
    GPSd sentences are parsed GPSd
    N2K parser use the project canboat
    NMEA183 sentences analysed : 