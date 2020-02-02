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

https://github.com/HaveAGitGat/Tdarr/blob/master/ServiceAdd.js

https://github.com/HaveAGitGat/Tdarr/blob/master/ServiceRemove.js

Place the files next to main.js in 'Tdarr/bundle' folder.

To add the service, open a terminal in that folder and run:
`node ServiceAdd.js`

For example, on Windows, a Tdarr service will be created:
![Service](https://i.imgur.com/uyFDiWj.png)

To remove the service, open a terminal in that folder and run:
`node ServiceRemove.js`

