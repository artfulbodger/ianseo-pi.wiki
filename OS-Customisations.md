## Add motd

Copy the motd script files into /etc/updates

## Webmin Custom Commands

Add both the cmd and html files for each command to /etc/webmin/Custom

The file names are the epoch time when they were created
- cmd file contains the details for the command and the webmin internal config for the command
- html file contains the html description for the command
- config file contains the webmin config for the custom commands display

## Raspberry Pi splash screen

We can replace the Splash screen displayed at boot.  replace the file loacted in /usr/share/plymouth/themes/pix/splash.png
``` bash
sudo cp ~/my_splash.png /usr/share/plymouth/themes/pix/splash.png
```

