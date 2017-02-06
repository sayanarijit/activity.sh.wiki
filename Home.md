# activity.sh

## What is it for
This script is for Linux/UNIX system admins to quickly and efficiently scan large list of hosts in the environment, run different pre-built checks on them, execute command through ssh and generate report of the findings.

## Requirements, pre-checks and pre-configuration
Most of the functions in this script runs ssh. So the basic requirements are:
* Required tools/programs that must be installed are: bash, ping, ssh (with sudo access), ssh-keygen (with sudo access), scp (with sudo access), sshpass, timeout, grep, cut, awk, xargs, find, nc.
* All the hosts to be scanned must have ssh enabled and must be accessible from the host running this script.
* A different script that imports ssh keys to other hosts is recommended to be mentioned in the "SET_SSH_KEY_SCRIPT" variable along with proper timeout of the script mentioned in "SSH_SET_KEY_TIMEOUT" variable. activity.sh will call this script in case 1st ssh with root login attempt fails.
* A directory with enough disk space must be mentioned in "REPORT_DIR" variable where all the generated reports will be stored. (by default it is user's home directory).
* A reference server must be mentioned in "REFERENCE_SERVER" to validate passwords of users running this script and a personal UNIX/Linux web server is recommended to be mentioned in "WEBSERVER" variable along with website directory mentioned in "WEBSITE_PATH" variable to publish the generated reports on website (by default localhost is mentioned). These servers must be accessible through ssh with root login without needing root password.
* If the activity.php file needs to be moved to any other directory, make sure it is mentioned in "WEBPAGE_FILE" variable.

## How to setup
1. [Download zip file] (https://github.com/sayanarijit/activity.sh/archive/master.zip)
```
wget https://github.com/sayanarijit/activity.sh/archive/master.zip
```
1. Extract zip
```
unzip master.zip
```
1. Modify script
```
cd activity.sh-master
vim activity.sh
```
1. Create path for website on webserver
```
sudo mkdir -p "/var/www/html/activity-reports"       # Assuming localhost is the webserver (must be running php)
```
1. Run script
```
chmod +x activity.sh
./activity.sh
```