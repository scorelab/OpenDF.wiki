 

**Requirements:**

1) Docker installed on your PC. Use the following guide to install: [Docker-Installation](https://docs.docker.com/engine/installation/ubuntulinux/)

2) OpenDF cloned onto your PC. Get OpenDF from here: [OpenDF](https://github.com/scorelab/OpenDF)

**Steps:**

1) First, you'll need to build the image.

cd to the OpenDF directory and run:

`sudo docker build -t my_opendf .`

_if this command gives an error_

> "docker build" requires exactly 1 argument(s).

> See 'docker build --help'.

> Usage:  docker build [OPTIONS] PATH | URL | -

> Build an image from a Dockerfile

_try_ 

`sudo docker build -t my_opendf ./`

2) We'll need a container with an OpenDF instance running inside it. Use command:

`sudo docker run --name my_first_odf_instance -i -t my_opendf`

That'll set up OpenDF in the container created by docker. 

>> Note: In order to use OpenDF properly, you'd require your user inserted into the SQL database. In that case, read the following steps: 

1) Enter MySQL by typing:  
` mysql -u root -p`

2) The password should be 'rooot'. If not, watch for two lines starting with "[INFO]" a bit further up at the end of the installation output. There you'll find the password. (This is a new feature which isn't part of the main OpenDF installation yet, but may be someday)

3) Then execute: 
`insert into User( username, password, email, name, level)  values('_username_', '_password_', 'anything@gmail.com', 'name', '12345678910');` put anything into the fields. 

That should setup OpenDF successfully. 

