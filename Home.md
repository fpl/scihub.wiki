# Scihub Downloader Wiki

**UPDATE: this contents are obsolete**

## Overview

This script permits downloading Sentinel satellite imagery from the [Copernicus Science Hub](https://scihub.copernicus.eu/). The script uses a simple [Sqlite](http://www.sqlite.org/) local database to store useful information about imagery and even a simple configuration file in the classical INI file format for general settings. It is not thought as a general download tool (at least currently), but it is much more flexible than the proposed shell scripts based on wget/curl as pointed in ESA documentation. Note that this script is written and tested under Python 2.x/3.x and is heavily based on a few add-on packages, that you should install before use.

## Getting started

First of all, you need to register at the SciHub site to get a pair of username/password to be used for all your downloads. Note that at the date of this notes, only two downloading processes per user are admitted, and even queries are subject to quota control. The script never downloads more than one file, so basically no more than two scripts could be run together from the same user at the same time.

The principle of the downloader is simple: it sends a multiple polygon-based queries via the SciHub webservice; then downloads the SAFE manifest files and the so found product archives (in zip format); creates original KML files to show the image skeletons and their essential information and finally stores all information in a local Sqlite database. At every new invocation the local database is updated with new entries and only those entries are downloaded, at least if not forced to download past entries again for some reasons. Therefore, you can easily move archive images elsewhere, force downloads, create lists of entries, try new queries, etc. All operations are controlled by simple command line options.

### Initialize the local sqlite database

You need to run once `scihub -c` in order to create an empty database for successive use. After that, a cronjob can be installed in order to collect data .zip files, manifest files and create the associate KML skeletons. The default name for the local database is `scihub.sqlite` but it can be overriden via command line option.

### Prepare a simple configuration file

A simple configuration INI file can be created in the user's home directory (with the name `.scihub.cfg`). A global configuration file `/usr/local/etc/scihub.cfg` can also be used instead. Global and user settings will be merged if both files are present. A typical file will looks like this:

    ;
    ; This is a comment block
    ;
    
    [Polygons]
    
    polygon1 = POLYGON((15.819485626219 40.855620164394,16.445706329344 40.855620164394,16.445706329344 41.120994219991,15.819485626219 41.120994219991,15.819485626219 40.855620164394))
    polygon2 = POLYGON((16.349232635497 40.791189284951,16.909535369872 40.791189284951,16.909535369872 41.131338714384,16.349232635497 41.131338714384,16.349232635497 40.791189284951))
    
    [Types]
    
    type1 = SLC
    type2 = GRD
    
    [Directions]
    
    direction1 = Descending
    direction2 = Ascending

    [Directories]

    directory1 = /some/path
    directory2 = /some/other/path

    [Authentication]
    username = XXXXXXXX
    password = YYYYYYY

Currently the configuration file can be used to issue a limited subset of possible queries. Basically, each query selects a polygon, direction and type of product. This will be possibly extended to include all types of specifications to select frames available in the rolling archive. The polygon specification uses WKT syntax and can be easily found by using `ogrinfo` on an existing vector file or by using a simple bounding box (i.e. `POLYGON(x_min y_min,x_max y_min,x_max y_max,x_min y_max,x_min y_min)`) on a known region of the world.
A `[General]` section can be used to provide useful defaults for all queries.