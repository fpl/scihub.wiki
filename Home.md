# Scihub Downloader Wiki

## Overview

This script permits downloading Sentinel satellite imagery from the [ESA Science Hub](https://scihub.esa.int/). The script uses a simple [Sqlite](http://www.sqlite.org/) local database to store useful information about imagery and even a simple configuration file in the classical INI file format for general settings. It is not thought as a general download tool (at least currently), but it is much more flexible than the proposed shell scripts based on wget/curl as pointed in ESA documentation. Note that this script is written and tested under Python 2.x and is heavily based on a few add-on packages, that you should install before use.

## Getting started

First of all, you need to register at the SciHub site to get a pair of username/password to be used for all your downloads. Note that at the date of this notes, only two downloading processes per user are admitted, and even queries are subject to quota control. The script never downloads more than one file, so basically no more than two scripts could be run together from the same user at the same time.

The principle of the downloader is simple: it sends a multiple polygon-based queries via the SciHub webservice; then downloads the SAFE manifest files and the so found product archives (in zip format); creates original KML files to show the image skeletons and their essential information and finally stores all information in a local Sqlite database. At every new invocation the local database is updated with new entries and only those entries are downloaded, at least if not forced to download past entries again for some reasons. Therefore, you can easily move archive images elsewhere, force downloads, create lists of entries, try new queries, etc. All operations are controlled by simple command line options.

### Initialize the local sqlite database

You need to run once `scihub -c` in order to create an empty database for successive use. After that, a cronjob can be installed in order to collect data .zip files, manifest files and create the associate KML skeletons. The default name for the local database is `scihub.sqlite` but it can be overriden via command line option.

### Prepare a simple configuration file

