# MySQL SETUP:
(First, install homebrew. Google how to do that)

STOP ANY OTHER MYSQL SERVER RUNNING ON UR MACHINE

`mysql.server stop`

Use homebrew to install mysql:

`brew install mariadb@10.1`

`brew link mariadb@10.1 (you may need to specify --force)`

Run "which mysql" command:

`which mysql` -> 
`/usr/local/opt/mariadb@10.1/bin/mysql `

Add the following three lines to your bash_profile or profile file:

`export MYSQL_HOME="/usr/local/opt/mariadb@10.1"`

`PATH="$MYSQL_HOME/bin:$PATH"`

`export PATH`

Check which installation scrip you have, it should show following when you run "which mysql_install_db":

`which mysql_install_db` -> 
`/usr/local/opt/mariadb@10.1/bin/mysql_install_db`

Run the install command:

`mysql_install_db`
**Note if this fails you probably run the wrong install_db script from an old mysql**

You can start / stop MariaDB with the following

`mysql.server start`

`mysql.server stop`

**Make sure you start the server before you build.**

**Make sure you put the username and password on the applications.properties file.**

**YOU DONT NEED A WORKBENCH INSTALLED. YOU ARE MAC USERS. SUPERIOR HUMAN BEINGS.**

After you start the server with "mysql.server start", open a client connection by using `mysql -u root -p`

RUN: `CREATE SCHEMA acm;`

RUN: `USE acm;`

Then, Copy the contents of the setup sql script in side `backend->src->main->resources->sql` and Paste it on the terminal.