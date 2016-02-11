![AusCover logo](http://qld.auscover.org.au/image/logo.png)

## About

AusCover is a network of remote sensing data product experts and producers in Australia. AusCover is the the remote sensing data facility of the Terrestrial Ecosystem Research Network (TERN, www.tern.org.au).

AusCover's data and systems network public enables access to science data products outside of institutional firewalls and via standard and interoperable file formats and services.

Low level data access services are: GeoServer and THREDDS.
Interoperable file formats are: GeoTIFF, netCDF4(-CF), PostGIS, and occasionally some other common formats such as shapefiles.

## Overview

1. Broaden the base of Peter's API for accessing FC from geoserver, to include thredds and multiple file formats
1. Share tools and development for both server-side and client-side data access and management.

None of this is particularly tricky; rather we want to use and demonstrate our data products and services in common and efficient ways.

## Functional overview

Many of these functions could be implemented in multiple ways. And some will be easy and a no-brainer for specific formats and/or service. The trick is to build a ubiquitous interface to all formats and services.

Some of these functions may exists in other repositories but together they encapsulate what we want to build.

#### 1. Data download

* Mirror selected files from remote servers, either as a standard process or a one-off
    * Space/time/regex selector
    * Index remote (remote server specific)
    * Index local (file system)
    * Find difference (mirrored structure)
    * Download (remote server specific)

#### 2. Server-side space/time subset

* Wrapper for different file formats
** GeoTIFF > GDAL
** netCDF > NCO
** other > other

#### 3. Reformatter

* GeoTIFF > netCDF-CF
* netCDF-CF > GeoTIFF
* Any > ASCII/CSV

#### 4. Web-enabled API

* Flask/Bottle/nodejs interface (server-side)
* JS interface (client-side)

#### 5. Formats and services configuration for efficient access

* Java memory
* Image mosaics
* Internal tiling (geotiff) and chunking (netcdf)
* WxS (testing, benchmarking, configuration and optimisation in geoserver and thredds)

#### 6. Metadata management

* Consistent information everywhere
** Landing pages
** GeoNetwork records
** Geoserver descriptions
** CF
* Management and maintenance
** Document DB (mongo)
** Python input/output schema translators
** JS front end
** Authentication


