## Build Pi form Scratch

### Getting the OS Ready

* Image SDcard with Raspbrry OS Lite


* Update installed stack
* Install PIXEL Desktop
* Install VNC Server
* Install the local browser
* Reboot

Run this script
``` bash
curl -sL https://raw.githubusercontent.com/artfulbodger/ianseo-pi/master/os%20files/installscripts/firstboot | bash -
```

* Enable Remote interfaces
  * `sudo raspi-config`
    * 5 Interface Options
    * P2 SSH
    * P3 VNC
  * Enable autologin to desktop
  * Change hostname to ianseo
* Reboot

### Install necessary packages for ianseo

A script has been provided to automate the installation of all ianseo dependancies.

Run the script using

``` bash
curl -sL  https://raw.githubusercontent.com/artfulbodger/ianseo-pi/master/os%20files/installscripts/ianseo-dependancies | bash -
```

### Ianseo configuration

The next steps will walk through configuration of the Apache webserver and the SQL database ready to run the ianseo install scripts.

#### Download and install Ianseo

Once all the packages and depancies have been installed download the latest ianseo release from ianseo.net, slecting the ZIP format version.

[https://www.ianseo.net/Releases.php](https://www.ianseo.net/Releases.php)

* Download the zip file from the Releases page above
* Unzip ianseo into the root website folder `sudo unzip <path to zip file> -d /var/www/ianseo/`

#### Apache Webserver setup

Once the Ianseo files have been unpacked we can set up apache

* Set up apache webserver
  * max_execution_time = 120
  * post_max_size = 16M
  * uplaod_max_filesize = 16M
  * Restart apache `sudo /etc/init.d/apache2 restart`
* Remove deault apache website
* Disable apache default virtual hosts and cleanup
* Add ianseo apache virtual host
* Delete the ianseo config file if present

Run the script using

``` bash
curl -sL  https://raw.githubusercontent.com/artfulbodger/ianseo-pi/master/os%20files/installscripts/php-config | bash -
````

#### SQL Database setup

Run the mysql security script to set the root password and remove test users and databases

``` bash
sudo mysql_secure_installation
```

The default mysql root user created when the database was created can only connect via a unix socket.  We need to change the root connection permissions to allow the ianseo installer script to run, create the users and database.

Log in to the mysql command line locally and run the root user update to permit access from localhost

``` bash
sudo mysql -u root -p
```
``` sql
UPDATE mysql.user SET plugin = 'mysql_native_password' WHERE User = 'root';
FLUSH PRIVILEGES;
EXIT;
```

#### Ianseo system setup

The following steps need to be completed on a local browser, they cannot be completed remotely.

* Open you local browser to [http://localhost](http://localhost)
* Agree to the GPL3 license and Accept
* Click continue if all checks are green.
* Delete the details in the READ Server column, we won't be using this.
* Enter the root user password in the ADMIN box at the bottom of the WRITE server column.
* Update ianseo using Modules -> Update Ianseo

#### SQL root user security

We now need to secure the root account back to the unix_socket authentication plugin

``` bash
sudo mysql -u root -p
```
``` sql
UPDATE mysql.user SET plugin = 'auth_socket' WHERE User = 'root';
FLUSH PRIVILEGES;
EXIT;
```
### Installing Webmin

A script has been provided to automate the installation of Webmin.

* Adds Webmin repository to APT Sources list
* Downloads and adds the GPG signing key to apt
* Installs dependancies
* updates apt and installs webmin
* Cleans up temporary files
* Downloads and adds custom command files
* Downloads and adds custom logo

Run the script using

``` bash
curl -sL  https://raw.githubusercontent.com/artfulbodger/ianseo-pi/master/os%20files/installscripts/webmin-install | bash -
```

#### Set up additional Webmin user

Create an additional non root Webmin User

 * Login into Webmin as user 'pi'
 * Navigate to Webmin -> Webmin Users
 * Click 'Create a new Priviledged User'
  * Username: ianseo
  * password: GoldenShot
  * Realname: Ianseo
  * Available Modules ->Other -> Custom Commands
  * Create
* Click back into new ianseo user
  * Click 'Custom Commands' under Available Modules
    * Can edit module configuration: No
    * Commands this user can run: All Commands
    * Can create and edit commands: No
    * Click Save
  * Click Save