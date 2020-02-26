# Using pm2:

Download the pm2 config file and place it next to main.js in the 'Tdarr/Bundle' folder:
https://raw.githubusercontent.com/HaveAGitGat/Tdarr/master/ecosystem.config.js

Open a terminal in 'Tdarr/Bundle' and install pm2:
`npm install pm2 -g`

Start Tdarr:
 `pm2 start ecosystem.config.js`

To stop Tdarr, run:
 `pm2 stop Tdarr`

Logs are stored inside `.pm2\logs` inside your home folder.




