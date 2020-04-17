## Docker
INSTALLATION - (Docker -- Easiest method):



There are 2 Docker containers:

    tdarr_aio - all-in-one Ubuntu image with MongoDB inside and hardware transcoding. 
    tdarr - Alpine image with MongoDB needed separately (no hardware transcoding yet).

###  tdarr_aio:

Please use the [tdarr.io Docker config tool](http://tdarr.io/tools) if you need help configuring the Docker run command.
 
 1. Pull the Tdarr Docker image:

        docker pull haveagitgat/tdarr_aio
        
2. Create a TdarrDB docker volume (recommended) else skip this step and replace 'TdarrDB' in the step below with any folder on your host machine where you want the MongoDB data to be kept.

        docker volume create TdarrDB
  
3. Run the container (change the '8265' on the left to your preferred port and add required volumes)

Linux/macOS:
         
         docker run -ti \
        -v /media:/home/Tdarr/Media \
 	    -v /home/user/Documents/Tdarr:/home/Tdarr/Documents/Tdarr \
        -p 8265:8265 \
        -v TdarrDB:/var/lib/mongodb \
        -v /etc/localtime:/etc/localtime:ro \
        haveagitgat/tdarr_aio

Windows:

         docker run -ti ^
        -v /media:/home/Tdarr/Media ^
 	    -v /home/user/Documents/Tdarr:/home/Tdarr/Documents/Tdarr ^
        -p 8265:8265 ^
        -v TdarrDB:/var/lib/mongodb ^
        haveagitgat/tdarr_aio

-ti : interactive terminal

Optional env variables:

       -e "DATA=/tdarr_documents_folder_inside_container"


Docker Compose Example

      tdarr_aio:
        image: haveagitgat/tdarr_aio
        container_name: tdarr_aio
        ports:
          -  8265:8265
        environment:
          - TZ=Europe/London
          - PUID=99
          - PGID=100
        volumes:
          - /your/tdarr/data/folder:/home/Tdarr/Documents/Tdarr
          - /your/tdarr/db/folder:/var/lib/mongodb
          - /your/media/folder:/home/Tdarr/media
          - /your/transcodecache/folder:/home/Tdarr/cache
          - /etc/localtime:/etc/localtime:ro

### tdarr:
1. Pull and run the MongoDB Docker container:

        docker pull mongo
        
        docker run -p 27017-27019:27017-27019 \
          -v data:/data/db \
          mongo:latest

2. Pull the Tdarr Docker image:

       docker pull haveagitgat/tdarr
  
3. Run the container (change the '8265' on the left to your preferred port and add required volumes)

       docker run -ti \
        -v /media:/home/Tdarr/Media \
        -v /home/user/Documents/Tdarr:/home/Tdarr/Documents/Tdarr \
        -p 8265:8265 \
        -e "MONGO_URL=mongodb://localhost:27017/Tdarr" \
        -v /etc/localtime:/etc/localtime:ro \
         haveagitgat/tdarr

Optional env variables:

       -e "BASE=/URL_base_path"
       -e "DATA=/tdarr_documents_folder_inside_container"
                
Visit localhost:8265 in a web browser to use the application

Docker Compose Example

     mongo:
        image: mongo:latest
        container_name: "mongo"
        hostname: mongo
        ports:
         -  27017-27019:27017-27019    
        environment:
          - MONGO_DATA_DIR=/data/db

      tdarr:
        image: haveagitgat/tdarr
        container_name: tdarr
        ports:
          -  8265:8265
        environment:
        - "MONGO_URL=mongodb://localhost:27017/Tdarr"
        volumes:
          - /your/tdarr/data/folder:/home/Tdarr/Documents/Tdarr
          - /your/media/folder:/home/Tdarr/media
          - /your/transcodecache/folder:/home/Tdarr/cache


## Unraid
For unRAID please see the following screenshots for the MongoDB and Tdarr container configs:
![](https://camo.githubusercontent.com/9fc7d2cfe3b7e3edfe7a9585ac6f9ea394be84c5/68747470733a2f2f692e696d6775722e636f6d2f716e50395968492e706e67)

![](https://camo.githubusercontent.com/f43dd7661bcea11f09e8df5a29f1fd8dc4352e69/68747470733a2f2f692e696d6775722e636f6d2f3757465530414a2e706e67)

Enabling hardware transcoding/nvenc with tdarr_aio:

Specifically the following three variables are required in your docker config:
* Extra Parameters = --runtime=nvidia
* NVIDIA_VISIBLE_DEVICES = GPU-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
* NVIDIA_DRIVER_CAPABILITIES = all

![](https://coding.fribbtastic.net/wp-content/uploads/2019/11/unRAIDSettings-1.png)


## Windows

Download MongoDB from the server tab (https://www.mongodb.com/download-center/community) and install

Download and install NodeJS 8: https://nodejs.org/dist/latest-v8.x/

Download the relevant Tdarr-Windows zip from https://github.com/HaveAGitGat/Tdarr/releases

Extract zip, open an ADMINISTRATOR **cmd** terminal in the 'bundle' folder and run the following:

    set MONGO_URL=mongodb://localhost:27017/Tdarr
    set PORT=8265
    set ROOT_URL=http://localhost/
    node --max_old_space_size=8152 main.js

Visit localhost:8265 in a web browser to use the application

(You may also need to install Git)

## MacOS)

Install MongoDB and run as a service as taken from https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/

     /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
     brew tap mongodb/brew
     brew install mongodb-community@4.2
     brew services start mongodb-community@4.2

Download and install NodeJS 8: https://nodejs.org/dist/latest-v8.x/

Install HandBrakeCLI using the following command in a terminal:

    brew install handbrake

Download the relevant Tdarr-macOS zip from https://github.com/HaveAGitGat/Tdarr/releases

Extract zip, navigate to 'Tdarr\bundle\programs\server', open a terminal and run 'npm install'.


Then open a terminal in the 'bundle' folder and run the following:

    export MONGO_URL=mongodb://localhost:27017/Tdarr
    export PORT=8265 
    export ROOT_URL=http://localhost/
    node --max_old_space_size=8152 main.js

Visit localhost:8265 in a web browser to use the application

(You may also need to install Git)

## Linux
### Detailed instructions for **Debian 10 (buster)** are here : https://github.com/HaveAGitGat/Tdarr/issues/95#issuecomment-562949868


### Linux (general)
Install MongoDB and run as a service

    sudo apt install -y mongodb-server 
    sudo service mongodb start

Download and install NodeJS 8: https://nodejs.org/dist/latest-v8.x/

Install HandBrakeCLI using the following 3 commands in a terminal:

      sudo add-apt-repository ppa:stebbins/handbrake-releases
      sudo apt-get update
      sudo apt-get install handbrake-cli handbrake-gtk

Download the relevant Tdarr-Linux zip from https://github.com/HaveAGitGat/Tdarr/releases

Extract zip, open a terminal in the 'bundle' folder and run the following:

     MONGO_URL=mongodb://localhost:27017/Tdarr PORT=8265 ROOT_URL=http://localhost/ node --max_old_space_size=8152 main.js

Visit localhost:8265 in a web browser to use the application








Setting Base URL:

Change Options tab Base URL:

`/tdarr`

Add the docker variable ROOT_URL

`-e 'ROOT_URL'='http://localhost/tdarr'`

Example proxy pass in nginx config:

`proxy_pass http://192.168.1.50:8265/tdarr/;`