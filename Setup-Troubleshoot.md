# *****If none of the solutions here are helpful, message on the project channel in discord. We will help you figure out the solution to your problem.*****

# JAVA Troubleshooting

**1. In the image below, look at the first 3 directories in the path. You should have them as well (Of course, they wont be the exact same. You should put the path to wherever you installed them in your computer.)**

**MAKE SURE YOU PUT THE PATH TO THE _"bin"_ FOLDER THAT IS INSIDE EACH OF THEM**

![System_Variables_Windows](https://github.com/calstatelaacm/SocialMediaApp/blob/V1.0_Master/Setup%20Resources/Variables_Windows.png)


***

While running `mvn package spring-boot:run` you might run into 

**No compiler is provided in this environment. Perhaps you are running on a JRE rather than a JDK?**

-> You don't have the correct Java folder in your PATH. You either have a JRE in the PATH, or you have both JRE and JDK in your PATH. Remove all the java folders from the PATH, and add only the Java JDK to the PATH.


***

# **MySQL Troubleshooting**

-> run `mysql -u root -p`

It should allow you to enter the password to your localhost. When you're inside the database, run: 

`show databases;`

It should list **acm** database. If it doesn't, create the acm database by following instruction in the **[SETUP GUIDE](https://github.com/calstatelaacm/SocialMediaApp/wiki/Setup-Guide)**


***

**If you are on windows 10, Search for "Services" in the Cortana search-bar.**
 
Find **MYSQL80** service and make sure it's running. Restart it if its already running.


***

Did you put the localhost **username** and **password** in the `application.properties` file? 

You will need to put your database username and password in the `application.properties` file
inside `src->main->resources` . You need to change the following properties to whatever your username and password is on your machine's localhost. 
I reccommend just changing it to **root** and **password** so that you don't have to worry about it:

**spring.datasource.username=root**

**spring.datasource.password=password**


***
