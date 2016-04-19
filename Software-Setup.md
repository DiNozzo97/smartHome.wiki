## Initial Preparation
Begin by writing the "smartHome.img" File to the SD card following [the guide on raspberrypi.org](https://www.raspberrypi.org/documentation/installation/installing-images/) appropriate to your Operating System.

## Setting up Remotely
* Windows
 * Download and install an SSH client such as [Putty](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html)
 * Connect to "pi@smartHome" and enter your password when prompted `default: smart`
* Linux/OSX
 * Simply open a terminal window and enter `ssh pi@smartHome` and enter your password when prompted `default: smart`

## Setting Up from the pi
* Enter the username "pi" and your password when prompted `default: smart`

## ALL METHODS CONTINUED...
**Make sure that all of the [Software Requirements](https://github.com/DiNozzo97/smartHome/wiki/Parts-List#software-requirements) have been met before continuing**

* Extract the 'Source Code' directory and place it's contents in your 'www' directory

* Import the database using `mysql -u root -p smartHouse < smartHouse.sql` (Where 'smartHouse.sql' is the full path to the SQL file, contained in the root of this git)

**We highly recommend changing the root user database password/pi password (`sudo raspi-config`) at this stage**


* Add a User in to the 'Users' Table with an MD5 Hash of your password

* Run `nano /var/www/assets/pythonFiles/doorBell.py` and set your Twillio Account Credentials and Phone Numbers

* Run `nano /var/www/assets/twillio/mainSMS.php` and enter your Twillio credentials

