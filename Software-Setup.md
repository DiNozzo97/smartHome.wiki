## Initial Preparation
Begin by uploading the `ASIP IO` example to your arduino of choice, making sure you've installed the library before trying! Next, make sure that your Raspberry Pi is powered and connected to your network (Wifi or Ethernet) and follow the steps below. 

## Setting up Remotely
* Windows
 * Download and install an SSH client such as [Putty](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html)
 * Connect to "pi@rasperrypi" and enter your password when prompted `default: raspberry`
* Linux/OSX
 * Simply open a terminal window and enter `ssh pi@raspberrypi` and enter your password when prompted `default: raspberry`

## Setting Up from the pi
* Enter the username "pi" and your password when prompted `default: raspberry`

## ALL METHODS CONTINUED...
**Make sure that all of the [Software Requirements](https://github.com/DiNozzo97/smartHome/wiki/Parts-List#software-requirements) have been met before continuing**

* Extract the 'Source Code' directory and place it's contents in your `www` directory

**From this point on it is assumed that your `www` directory is in the `/var/` directory**

* Import the database using `mysql -u root -p smartHouse < smartHouse.sql` (Where 'smartHouse.sql' is the full path to the SQL file, contained in the root of this git)

**We highly recommend changing the root user database password/pi password (`sudo raspi-config`) at this stage**

* Head over to [Twilio](https://twilio.com) and create an account

* `nano /var/www/assets/credential.php` and update your Database/Twilio credentials

* `nano /var/www/assets/pythonFiles/doorBell.py` and enter you twilio credentials/phone numbers

* `nano /var/www/assets/pythonFiles/python_asip_client/dataLogger.py` and update the Database credentials (if you changed them!)

* Add a user in to the 'Users' Table with an MD5 hash of your password (either use the command line or PhpMyAdmin)

Now lets setup the startup script, run the following commands:

`cd`

`mkdir logs`

`sudo crontab -e`

`@reboot sh /var/www/assets/launcher.sh >/home/pi/logs/cronlog 2>&1`

**FINISHED: Now visit [Usage Instructions](https://github.com/DiNozzo97/smartHome/wiki/Usage-Instructions)**
