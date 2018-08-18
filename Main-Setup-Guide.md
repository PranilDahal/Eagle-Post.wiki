_You are expected to know the basics of JAVA and MYSQL for working on this project. However, if you aren't too familiar with them, its not the end of the world. With help from us, you can easily learn and be able to contribute to the project._
_Feel free to ask for help._


### If you're unable to do a full setup with the help of this guide, come ask for help during the first meeting. We will help you out!! 


## STEP 1 
**JDK setup:** 
You should have JDK 8 or later installed in your system. It should also be in your PATH. 

If you don't, set it up by following instructions on [Java 8 Setup Guide](https://github.com/calstatelaacm/SocialMediaApp/wiki/Java-8-Setup)


To verify that java is setup, run "java -version". You should get:

    "java version "1.8.0_111"
    Java(TM) SE Runtime Environment (build 1.8.0_111-b14)
    Java HotSpot(TM) 64-Bit Server VM (build 25.111-b14, mixed mode)"

OR SOMETHING CLOSE.

**If you are having issues, visit the [TROUBLESHOOT PAGE](https://github.com/calstatelaacm/SocialMediaApp/wiki/SETUP-TROUBLESHOOT) to find solutions to common setup problems.**

***

## STEP 2
**Clone the project from Github:**
git clone https://github.com/calstatelaacm/SocialMediaApp.git


***


## STEP 3 
**MYSQL Setup:**
You should have MYSQL setup in your machine. If you don't, then download it.

For windows, you can get the **MSI installer** from https://dev.mysql.com/downloads/windows/installer/. Install the developer package.

Get the latest version. 8.0+ is recommended.

Run "mysql --version"
It should give you something like:

	mysql  Ver 8.0.12 for Win64 on x86_64 (MySQL Community Server - GPL)

If it doesn't work, verify the following:
1. **Is mysql in your PATH?** (Add mysql bin folder to your path)
2. **Is mysql service running?** (You must have it running)

You will need to put your database username and password in the _application.properties_ file
inside _ src->main->resources_ . You need to change the following properties to whatever your username and password is on your machine's localhost. 
I reccommend just changing it to **root** and **password** so that you don't have to worry about it:

**spring.datasource.username=root**

**spring.datasource.password=password**


**If you are having issues, visit the [TROUBLESHOOT PAGE](https://github.com/calstatelaacm/SocialMediaApp/wiki/SETUP-TROUBLESHOOT) to find solutions to common setup problems.**

***


## STEP 4
**Maven setup:**
Maven is downloadable as a zip file at http://maven.apache.org/download.cgi. 
Only the binaries are required, so look for the link to apache-maven-{version}-bin.zip or apache-maven-{version}-bin.tar.gz.

Once you have downloaded the zip file, unzip it to your computer. Then add the bin folder to your path.
To test the Maven installation, run mvn from the command-line: _"mvn -v"_

You should get something like:

    Apache Maven 3.5.4 (1edded0938998edf8bf061f1ceb3cfdeccf443fe; 2018-06-17T11:33:14-07:00)
    Maven home: D:\apache-maven-3.5.4\bin\..
    Java version: 1.8.0_111, vendor: Oracle Corporation, runtime: D:\Program Files\java\jre
    Default locale: en_US, platform encoding: Cp1252
    OS name: "windows 10", version: "10.0", arch: "amd64", family: "windows" OR SOMETHING CLOSE


**If you are having issues, visit the [TROUBLESHOOT PAGE](https://github.com/calstatelaacm/SocialMediaApp/wiki/SETUP-TROUBLESHOOT) to find solutions to common setup problems.**

***

## STEP 5
**You are expected to have eclispe setup and java path configured inside eclipse in your machine.**

`"mvn eclipse:eclipse"` in the project root directory.

This will setup your project and create necessary eclipse files so you can work in eclipse.


***


## STEP 6
**Open eclipse**
_File->Import_

_Maven -> Existing maven projects_

Import the project folder from whereever you cloned it at

***


## STEP 7 
**MYSQL Configuration**
Go to mysql workbench (or you can directly do it from the commandline/terminal) and run:

`CREATE SCHEMA acm;`

After that, go to _scr->main->resources->sql_ inside the project.

You will see a couple of scripts in there. RUN THEM ALL ONE AT A TIME (INSIDE THE ACM DATABASE)

***** INSIDE THE ACM DATABASE ***********

***MAKE SURE the acm schema is selected.***


**If you're in workbench, _double click the acm schema on the left_. If you're in command line, run the command **

`USE acm;`


**If you are having issues, visit the [TROUBLESHOOT PAGE](https://github.com/calstatelaacm/SocialMediaApp/wiki/SETUP-TROUBLESHOOT) to find solutions to common setup problems.**

***


## STEP 8
**Frontend Setup**
Follow "instructions" in [here](https://github.com/calstatelaacm/SocialMediaApp/wiki/Frontend-Setup-Guide)


***


## STEP 9
**Test you setup**
From the project root directory (the place where you see Pom.xml), run the following command:

`mvn clean install` 

**It is a heavy command; be careful while running it on a weak computer. `MAY OVERHEAT. MAY BURN. IDK. BE CAREFUL` **

This will take a long time. 

It basically cleans the project and creates a fresh build. 
It has to install all the npm packages and spring boot dependencies that we need for the software 

(`this only happens once`. After that, the packages will stay in your computer and the builds will get MUCH faster).

After that, run: 

`mvn --projects backend spring-boot:run`

This will deploy the jar file from the backend (to localhost) which contains all the build files to run the app.


Go to **localhost:8080**

Go to **localhost:8080/SetupTest**

These urls should be functional. 

**The former is the main website. The latter should return some values from the database.**


**If you are having issues, visit the [TROUBLESHOOT PAGE](https://github.com/calstatelaacm/SocialMediaApp/wiki/SETUP-TROUBLESHOOT) to find solutions to common setup problems.**

***