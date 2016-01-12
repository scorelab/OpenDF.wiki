#### Installing Packages
For setting up and deploying the app you need the following packages:

#####For fixing seluth kit dependency:

Install Java:

>sudo apt-get update

>sudo apt-get install python-software-properties

>sudo add-apt-repository ppa:webupd8team/java

>sudo apt-get update

>sudo apt-get install openjdk-7-jdk

Install Maven:

>sudo apt-get install maven maven2

#####For setting up the database:

Install Mysql:

>sudo apt-get install mysql-client-core-5.5 mysql-server-core-5.5 mysql-server-5.5 mysql-server mysql-client

#####For building the sleuthkit:

>sudo apt-get install git automake libtool build-essential

#####For Deploying OpenDF

Install Glassfish:

>wget download.java.net/glassfish/4.0/release/glassfish-4.0.zip

>sudo apt-get install unzip

>sudo unzip glassfish-4.0.zip -d /opt