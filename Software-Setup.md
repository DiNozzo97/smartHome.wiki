## Initial Preparation
Begin by writing the "smartHome.img" File to the SD card following [the guide on raspberrypi.org](https://www.raspberrypi.org/documentation/installation/installing-images/) appropriate to your Operating System.

## Setting Up Remotely
* Windows
 * Download and install an SSH client such as [Putty](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html)
 * Connect to "pi@smartHome" and enter your password when prompted `default: smart`
* Linux/OSX
 * Simply open a terminal window and enter `ssh pi@smartHome` and enter your password when prompted `default: smart`

## Setting Up from the pi
* Enter the username "pi" and your password when prompted `default: smart`

## ALL METHODS CONTINUED...
**Make sure that all of the Software Requirements have been met before continuing**

* Import the Database by entering the following command: `mysql -u root -p smartHouse < /var/www/db.sql` 

**We highly recommend changing the root account password at this stage**

* Add a User in to the 'Users' Table with an MD5 Hash of your password

* Run `nano /var/www/assets/pythonFiles/doorBell.py` and set your Twillio Account Credentials and Phone Numbers

* Run `nano /var/www/assets/twillio/mainSMS.php` and enter your Twillio credentials


