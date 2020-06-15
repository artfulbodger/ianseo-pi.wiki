## Installing NodeJS LTS 12
``` bash
# As root
curl -sL https://deb.nodesource.com/setup_12.x | bash -
apt-get install -y nodejs
```

## Copy Timing-NodeJS onto the Pi
I copied the Folder into the home directory of the pi user /home/pi/WATiming

install dependencies `npm install`

## Create systemd service to start and stop WATiming

Create a new service file /etc/systemd/system/Timing.service 

```
[Unit]
Description=Timing for Archery
After=network.target

[Service]
WorkingDirectory=/home/pi/WATiming
ExecStart=/usr/bin/nodejs /home/pi/WATiming/app.js  
Restart=always
RestartSec=5
StandardOutput=syslog
StandardError=syslog
SyslogIdentifier=WATiming
StandardOutput=syslog
StandardError=syslog
User=pi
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