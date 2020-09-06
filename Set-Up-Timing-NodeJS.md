## Copy Timing-NodeJS onto the Pi
I copied the Folder into the home directory of the pi user /home/pi/WATiming

install dependencies `npm install`

## Set up WATiming

* Install NodeJS
* Install WATiming using npm in /var/www/WATiming/
* Clean up npm logs
* Create Timing.service and add to systemctl

 Run the script using

``` bash
curl -sL https://raw.githubusercontent.com/artfulbodger/ianseo-pi/master/os%20files/installscripts/WATiming-install | bash -
```

## Controlling Timing.service

- Start
  - ```sudo systemctl start Timing.service```
- Stop
  - ```sudo systemctl stop Timing.service```
- Status
  - ```sudo systemctl status Timing.service```