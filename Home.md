# Scihub Downloader Wiki

## Overview

This script permits downloading Sentinel satellite imagery from the [ESA Science Hub](https://scihub.esa.int/). The script uses a simple [Sqlite](http://www.sqlite.org/) local database to store useful information about imagery and even a simple configuration file in the classical INI file format for general settings. It is not thought as a general download tool (at least currently), but it is much more flexible than the proposed shell scripts based on wget/curl as pointed in ESA documentation. Note that this script is written and tested under Python 2.x and is heavily based on a few add-on packages, that you should install before use.

## Getting started

First of all, you need to register at the SciHub site to get a pair of username/password to be used for all your downloads. Note that at the date of this notes, only two downloading processes per user are admitted, and even queries are subject to quota control. The script never downloads more than one file, so basically no more than two scripts could be run together from the same user at the same time.

### Initialize local sqlite database

You need to run once `scihub -c` in order to create an empty database for successive use. After that, a cronjob can be installed in order to collect data .zip file, manifest file and 