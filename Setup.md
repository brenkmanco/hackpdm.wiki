# Overview

The point of HackPDM is to support a Linux server.  It should work fine with a Windows server, but that's much harder!

We have taken very few security measures, because it is assumed that this will be installed and accessed only within a secure intranet (behind a firewall).

We trust that our users are at least ethical, if not smart.

# Basic Requirements

- A PWA directory (for example C:\pwa)
- PostgreSQL server
- WebDav server
- SolidWorks

# PWA Directory

Create a directory for storing the files locally.  Putting the PWA directory on a separate SSD drive is recommended, especially for large projects, with many files, and big assemblies.  You should also have Windows index the PWA directory.

HackPDM is designed to reduce local storage requirements.  My local PWA contains 39000 files, in 2600 folders, making 35 GB of data.  However, my WebDav repository contains 200000 files, making 264 GB.

# PostgreSQL Server

## Server Config

Follow a guide, like this one:

https://www.digitalocean.com/community/tutorials/how-to-install-postgresql-on-ubuntu-20-04-quickstart

You will need to enable network access to the PostgreSQL database (assuming you are not running it locally on Windows).  That involves editing the postgresql.conf and the pg_hba.conf files.

## Database Setup

You will need to populate a database with the required tables and initial data.  There is a setup SQL script here:

https://github.com/brenkmanco/hackpdm/blob/master/HackPDM_CSharp/support/db_setup.sql

Assuming your user has access to the database, and that the database is named "hackpdm", you can execute the script on the PostgreSQL server like this:

`$ cat db_setup.sql | psql hackpdm`

The script creates 2 users: "admin" and "demo".

# WebDav server

Follow a guide, like this one:

https://www.techrepublic.com/article/how-to-enable-webdav-on-your-ubuntu-server/

# Configuration

## Profile Manager

The profile manager creates a configuration file in your user directory.

![image](https://user-images.githubusercontent.com/7604932/193078803-a6a70b66-1697-4c06-8e79-b7f802364487.png)

You can find the config file here:

`C:\Users\<your user>\AppData\Local\HackPDM\HackPDM.exe_Url_<build ref hex string>\1.0.<other numbers>\user.config`

## Configuration

### PostgreSQL

- **DbURL:** URL or IP address for the PostgreSQL host
- **DbPort:** PostgreSQL listens on port 5432 by default
- **DbUser:** whatever user name you set up for PostgreSQL
- **DbPass:** whatever password you set up for the PostgreSQL user
- **DbName:** The name of the database you created in the PostgreSQL server

### WebDav

- **DavURL:** URL or IP address for the WebDav server
- **DavPort:** Probably port 80, since we don't support SSL
- **DavUser:** Probably not needed, since we aren't doing Basic Auth, or anything like that
- **DavPass:** Probably not needed
- **DavPath:** Any path beyond the URL to reach the WebDav server (could be simply "/", depending on your setup)

### PWA

- **WorkPath:** full path to your PWA directory (e.g. C:\pwa)

### User

- **Username:** The login_name in the hp_user table for the user you want to log in as (e.g. admin)
- **Password:** The passwd in the hp_user table for the user you want to log in as (e.g. admin)

## Config File

You can copy an existing config file, rather than filling in the Profile Manager.  But, first you need use the Profile Manager to create an empty config file.  This can be done by leaving all fields blank, and clicking Commit.  When the error box appears, click Cancel.  Then copy the config file you want over the top of the empty one.
