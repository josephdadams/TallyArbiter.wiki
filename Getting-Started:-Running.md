# Running the software

## Run Directly in Node:
You can run the process directly in the command line/terminal window. This window will need to stay open for the process to continue running.

1. Open a terminal window and change directory to the folder where you placed the source code.
1. Type `node index.js` within this folder to run the program. *If this folder does not contain a `config.json` configuration file, a new one will be created the next time you use the API or the Settings page.*

## Run as a service:
In many cases, you will want TallyArbiter to open automatically. Here are a few methods to use:

### Using PM2 on Linux/Mac/Windows:
1. Open a terminal window and change directory to the folder where you placed the source code.
1. Install the Node.js library, `pm2`, by typing `npm install -g pm2`. This will install it globally on your system.
1. After `pm2` is installed, type `pm2 start index.js --name TallyArbiter` to daemonize it as a service.
1. If you would like it to start automatically upon bootup, type `pm2 save` and then `pm2 startup` and follow the instructions on-screen.
1. To view the console output while running the software with `pm2`, type `pm2 logs TallyArbiter`.

### Using Systemd on Linux:
Make a new systemd unit file with the following:

```
[Unit]
Description=Tally Arbiter
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=/usr/bin/node /home/pi/tallyarbiter/index.js
User=pi
Restart=on-failure
KillSignal=SIGINT
TimeoutStopSec=60

[Install]
WantedBy=multi-user.target
```

Save it in the home directory as tally.service and then run:
* `sudo cp tally.service /etc/systemd/system/tally.service`
* `sudo chmod 644 /etc/systemd/system/tally.service`
* `sudo systemctl start tally`
* `sudo systemctl enable tally`

### Running as a Service on Windows:
Follow the instructions to set up Tally Arbiter to run via `pm2`. Then run these commands:
* `npm install pm2-windows-startup -g`
* `pm2-startup install`
* `pm2 save`

#Notes:
This program runs an HTTP server listening on port `4455`. If this port is in use and cannot be opened, you will receive an error.

Upon startup, the program will enumerate through all stored incoming tally connections and open them.