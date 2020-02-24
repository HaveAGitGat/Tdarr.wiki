# Using pm2:

Download the pm2 config file and place it next to main.js in the 'Tdarr/Bundle' folder:
https://github.com/HaveAGitGat/Tdarr/blob/master/ecosystem.config.js

Open a terminal in 'Tdarr/Bundle' and install pm2:
`npm install pm2 -g`

Start Tdarr:
 `pm2 start ecosystem.config.js`

To stop Tdarr, run:
 `pm2 stop Tdarr`

Logs are stored inside `.pm2\logs` inside your home folder.




# Other method:
## Step 1

### Windows:
Open up as terminal and install the following package:
`npm install -g node-windows`

Then open up a terminal in in the 'Tdarr/bundle' package folder (where main.js is located) and run:

`npm link node-windows`

### Linux:
Open up as terminal and install the following package:
`npm install node-linux`

### MacOS:
Open up as terminal and install the following package:
`npm install node-mac`

## Step 2
Download the following 2 files (they will be included in the Tdarr packages in the next release):

https://raw.githubusercontent.com/HaveAGitGat/Tdarr/master/ServiceAdd.js

https://raw.githubusercontent.com/HaveAGitGat/Tdarr/master/ServiceRemove.js

Place the files next to main.js in 'Tdarr/bundle' folder.

To add the service, open a terminal in that folder and run:
`node ServiceAdd.js`

For example, on Windows, a Tdarr service will be created:
![Service](https://i.imgur.com/uyFDiWj.png)

To remove the service, open a terminal in that folder and run:
`node ServiceRemove.js`

