_You are expected to know the basics of JAVA and MYSQL for working on this project. However, if you aren't too familiar with them, its not the end of the world. With help from us, you can easily learn and be able to contribute to the project._
_Feel free to ask for help._

## STEP 1 
**JDK setup:** 
You should have JDK 8 or later installed in your system. It should also be in your PATH.
To verify this, run "java -version". You should get:

    **_"java version "1.8.0_111"_**
    **_Java(TM) SE Runtime Environment (build 1.8.0_111-b14)_**
    **_Java HotSpot(TM) 64-Bit Server VM (build 25.111-b14, mixed mode)" _**

OR SOMETHING CLOSE.


***


## STEP2 
**MYSQL Setup:**
You should have MYSQL setup in your machine. If you don't, then download it.
For windows, you can get the installer from https://dev.mysql.com/downloads/windows/installer/. Install the developer package.

Get the latest version. 8.0+ is recommended.

Run "mysql --version"
It should give you something like:

	**_mysql  Ver 8.0.12 for Win64 on x86_64 (MySQL Community Server - GPL)_**

If it doesn't work, verify the following:
1. **Is mysql in your PATH?** (Add mysql bin folder to your path)
2. **Is mysql service running?** (You must have it running)

You will need to put your database username and password in the _application.properties_ file
inside _ src->main->resources_ . You need to change the following properties to whatever your username and password is on your machine's localhost. 
I reccommend just changing it to **root** and **password** so that you don't have to worry about it:

**spring.datasource.username=root**

**spring.datasource.password=password**


***


STEP 3