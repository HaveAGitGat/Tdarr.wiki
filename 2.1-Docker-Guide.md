
Let's take a look at the default docker run command:

(If on Windows replace the \ at the end of each line with ^)



     docker run -ti \
    -v /media:/home/Tdarr/Media \
    -v /home/user/Documents/Tdarr:/home/Tdarr/Documents/Tdarr \
    -p 8265:8265 \
    -v TdarrDB:/var/lib/mongodb \
    -v /etc/localtime:/etc/localtime:ro \
    haveagitgat/tdarr_aio

Each line which begins with -v is a volume mapping. A volume on the host machine (on the left) is mapped to a volume inside the container (on the right).

You need to change the host mappings to suit your host machine. If your media is in multiple locations, you can add as many volume mappings you wish.

For example:

     docker run -ti \
    -v C:\Movies:/home/Tdarr/Media/Movies \
    -v C:\TVShows:/home/Tdarr/Media/TVShows \
    -v /home/user/Documents/Tdarr:/home/Tdarr/Documents/Tdarr \
    -p 8265:8265 \
    -v TdarrDB:/var/lib/mongodb \
    -v /etc/localtime:/etc/localtime:ro \
    haveagitgat/tdarr_aio


So now when you're using Tdarr, in the source folder if you put the following:
![source](https://i.imgur.com/nE6Damr.png)

It will point to the files in `C:\Movies`



The following line relates to where Tdarr stores various files such as plugins, backups and samples:

`-v /home/user/Documents/Tdarr:/home/Tdarr/Documents/Tdarr \`

Change the left side only. For example:

`-v C:\Users\User\Documents\Tdarr:/home/Tdarr/Documents/Tdarr \`




The following line relates to where the database is stored:

`-v TdarrDB:/var/lib/mongodb \`

Change the left side only, for example:

`-v C:\Users\User\Documents\TdarrDB:/var/lib/mongodb \`




If on Windows you can remove the following line:

`-v /etc/localtime:/etc/localtime:ro \`

