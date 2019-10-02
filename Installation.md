## Docker
INSTALLATION - (Docker -- Easiest method):

    Pull and run the MongoDB Docker container:

     docker pull mongo
     
     docker run -p 27017-27019:27017-27019 \
       -v data:/data/db \
       mongo:latest

    Pull the Tdarr Docker image:

    docker pull haveagitgat/tdarr

    Run the container (change the '8265' on the left to your preferred port and add required volumes)

    docker run -ti --rm \
     --net=host \
     -v /media/mount/:/media \
     -v /home/z/Documents/Tdarr:/home/Tdarr/Documents/Tdarr \
     -p 8265:8265 \
     -e "MONGO_URL=mongodb://localhost:27017/Tdarr" \
      haveagitgat/tdarr

Visit localhost:8265 in a web browser to use the application

## Unraid
For unRAID please see the following screenshots for the MongoDB and Tdarr container configs:
![](https://camo.githubusercontent.com/9fc7d2cfe3b7e3edfe7a9585ac6f9ea394be84c5/68747470733a2f2f692e696d6775722e636f6d2f716e50395968492e706e67)

![](https://camo.githubusercontent.com/f43dd7661bcea11f09e8df5a29f1fd8dc4352e69/68747470733a2f2f692e696d6775722e636f6d2f3757465530414a2e706e67)
