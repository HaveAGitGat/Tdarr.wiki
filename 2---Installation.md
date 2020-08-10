

### Tdarr video tutorial mini-series (In progress): 

Part 1: Overview - https://streamable.com/f8bnni

Part 2: Setup -

Part 3: Libraries - https://streamable.com/2aw3fe

Part 4: Plugins -

Part 5: Workers - https://streamable.com/hyem6l
‎

## Docker

Containers:

For Patreon supporters (early features/bug fixes) https://www.patreon.com/Tdarr

    haveagitgat/tdarr:pro_nightly
    haveagitgat/tdarr:pro_latest
    haveagitgat/tdarr:pro_x.xxx

Free containers (several versions behind Pro)

    haveagitgat/tdarr:latest
    haveagitgat/tdarr:x.xxx
    haveagitgat/tdarr_aio:latest
    haveagitgat/tdarr_aio:x.xxx

The `tdarr` and `tdarr_aio` free containers are the exact same as of v1.1091 (24th May 2020). They both have:

    Ubuntu image with MongoDB inside and hardware transcoding (NVENC and QSV)

`tdarr` used to be an Alpine image with a MongoDB container needed separately. It is preferred you use `tdarr` instead of `tdarr_aio`












### INSTALLATION - (Docker -- Easiest method):

Please use the [tdarr.io Docker config tool](http://tdarr.io/tools) if you need help configuring the Docker run command. If you are new to Docker, have a look at:
https://github.com/HaveAGitGat/Tdarr/wiki/2.1-Docker-Guide

 
 1. Pull the Tdarr Docker image:

        docker pull haveagitgat/tdarr
        
2. Create a TdarrDB docker volume (recommended) else skip this step and replace 'TdarrDB' in the step below with any folder on your host machine where you want the MongoDB data to be kept.

        docker volume create TdarrDB
  
3. Run the container (change the '8265' on the left to your preferred port and add required volumes)

Linux/macOS:
         
         docker run -ti \
             -v /media/drive/Movies:/home/Tdarr/Media/Movies \
             -v /appdata/:/home/Tdarr/Documents/Tdarr \
             -v /appdata/TdarrDB:/var/lib/mongodb \
             -p 8265:8265 \
             -e "TZ=Europe/London" \
             --network="bridge" \
             -e PUID=1000 \
             -e PGID=1000 \
             -e "NVIDIA_DRIVER_CAPABILITIES=all" \
             -e "NVIDIA_VISIBLE_DEVICES=all" \
             --gpus=all \
             --device=/dev/dri:/dev/dri  \
             --rm \
             --name=tdarr \
             --log-opt max-size=10m \
             --log-opt max-file=5 \
          haveagitgat/tdarr:pro_nightly

Windows (No GPU transcoding with NVENC/QSV):

         docker run -ti ^
             -v C:\Users\username\Desktop\Movies:/home/Tdarr/Media/Movies ^
             -v C:\Users\username\Desktop\tdarr:/home/Tdarr/Documents/Tdarr ^
             -v C:\Users\username\Desktop\tdarr\TdarrDB:/var/lib/mongodb ^
             -p 8265:8265 ^
             -e "TZ=Europe/London" ^
             --network="bridge" ^
             -e PUID=1000 ^
             -e PGID=1000 ^
             --rm ^
             --name=tdarr ^
             --log-opt max-size=10m ^ 
             --log-opt max-file=5 ^
             haveagitgat/tdarr


Optional env variables:

       -e "DATA=/tdarr_documents_folder_inside_container"
       -e "HandBrakePath=/path/to/your/own/HandBrakeBinary"
       -e "FFmpegPath=/path/to/your/own/FFmpegBinary"


Docker Compose Example

      tdarr:
        image: haveagitgat/tdarr
        container_name: tdarr
        ports:
          -  8265:8265
        environment:
          - TZ=Europe/London
          - PUID=99
          - PGID=100
        volumes:
          - /your/tdarr/data/folder:/home/Tdarr/Documents/Tdarr
          - /your/tdarr/data/folder/db:/var/lib/mongodb
          - /your/media/folder:/home/Tdarr/media
          - /your/transcodecache/folder:/home/Tdarr/cache
          - /etc/localtime:/etc/localtime:ro

## Unraid
For unRAID please see the following screenshots for the MongoDB and Tdarr container configs:
![](https://camo.githubusercontent.com/9fc7d2cfe3b7e3edfe7a9585ac6f9ea394be84c5/68747470733a2f2f692e696d6775722e636f6d2f716e50395968492e706e67)

![](https://camo.githubusercontent.com/f43dd7661bcea11f09e8df5a29f1fd8dc4352e69/68747470733a2f2f692e696d6775722e636f6d2f3757465530414a2e706e67)

Enabling hardware transcoding/nvenc with tdarr:

Specifically the following three variables are required in your docker config:
* Extra Parameters = --runtime=nvidia
* NVIDIA_VISIBLE_DEVICES = GPU-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
* NVIDIA_DRIVER_CAPABILITIES = all

![](https://coding.fribbtastic.net/wp-content/uploads/2019/11/unRAIDSettings-1.png)









## Windows

Download MongoDB from the server tab (https://www.mongodb.com/download-center/community) and install

Download and install NodeJS 8.16.1: https://nodejs.org/download/release/v8.16.1/

Download the relevant Tdarr-Windows zip from https://github.com/HaveAGitGat/Tdarr/releases

Extract zip, open an ADMINISTRATOR **cmd** terminal in the 'bundle' folder and run the following:

    set MONGO_URL=mongodb://localhost:27017/Tdarr
    set PORT=8265
    set ROOT_URL=http://localhost/
    node --max_old_space_size=8152 main.js

Visit localhost:8265 in a web browser to use the application








## MacOS

Install MongoDB and run as a service as taken from https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/

     /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
     brew tap mongodb/brew
     brew install mongodb-community@4.2
     brew services start mongodb-community@4.2

Download and install NodeJS 8.16.1: https://nodejs.org/download/release/v8.16.1/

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

## Linux
### Detailed instructions for **Debian 10 (buster)** are here : https://github.com/HaveAGitGat/Tdarr/issues/95#issuecomment-562949868


### Linux (general)
Install MongoDB and run as a service

    sudo apt install -y mongodb-server 
    sudo service mongodb start

Download and install NodeJS 8.16.1: https://nodejs.org/download/release/v8.16.1/

Install HandBrakeCLI using the following 3 commands in a terminal:

      sudo add-apt-repository ppa:stebbins/handbrake-releases
      sudo apt-get update
      sudo apt-get install handbrake-cli handbrake-gtk

Download the relevant Tdarr-Linux zip from https://github.com/HaveAGitGat/Tdarr/releases

Extract zip, open a terminal in the 'bundle' folder and run the following:

     MONGO_URL=mongodb://localhost:27017/Tdarr PORT=8265 ROOT_URL=http://localhost/ node --max_old_space_size=8152 main.js

Visit localhost:8265 in a web browser to use the application








Setting Base URL:

Add the env variable ROOT_URL and BASE

    -e 'ROOT_URL'='http://localhost/tdarr'
    -e BASE=/tdarr

Example proxy pass in nginx config:

`proxy_pass http://192.168.1.50:8265/tdarr/;`