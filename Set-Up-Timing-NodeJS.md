## Installing NodeJS LTS 12
``` bash
# As root
curl -sL https://deb.nodesource.com/setup_12.x | bash -
apt-get install -y nodejs
```

## Copy Timing-NodeJS onto the Pi
I copied the Folder into the home directory of the pi user /home/pi/Timing-NodeJS

## Create systemd service to start and stop Timing-NodeJS

Create a new service file /etc/systemd/system/Timing.service 

```
[Unit]
Description=Timing for Archery
After=network.target

[Service]
WorkingDirectory=/home/pi/Timing-NodeJS
ExecStart=/usr/bin/nodejs /home/pi/Timing-NodeJS/app.js  
Restart=always
RestartSec=5
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=Timing-NodeJS
StandardOutput=syslog
StandardError=syslog
User=ianseo
Environment=NODE_ENV=production

[Install]
WantedBy=multi-user.target
```
### Make it executable
``` sudo chmod +a /etc/systemd/system/Timing.service```

### Update systemd
``` sudo systemctl daemon-reload```


## Controlling Timing.service

- Start
  - ```sudo systemctl start Timing.service```
- Stop
  - ```sudo systemctl stop Timing.service```
- Status
  - ```sudo systemctl status Timing.service```