## Copy Timing-NodeJS onto the Pi
I copied the Folder into the home directory of the pi user /home/pi/WATiming

install dependencies `npm install`

## Set up WATiming

* Install NodeJS
* Create Timing.service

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