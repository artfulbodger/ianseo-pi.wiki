## Adding customisations to OS

* Add motd files
* Update spalsh screen
* Update pi user desktop

Run the following script

```bash
curl -sL https://raw.githubusercontent.com/artfulbodger/ianseo-pi/master/os%20files/installscripts/oscustomisations | bash -
```

#### Additional Manual Steps

 * Change 'pi' user password
 * Disbale Bluetooth
 * Set WiFi Country Code
 * Disable Screen Saver
 * Clean up all temporary Install ZIP files from download location
 * Empty Wastebasket
 * Clear command history `history -c`