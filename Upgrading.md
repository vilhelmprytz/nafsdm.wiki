**This guide currently does not work. Update scripts will be released with version 1.2.**

From version 1.2 and after, semi-automatic upgrading is in place. With version 1.2, we also released upgrade scripts for 1.0.1-stable and 1.1-stable.

This guide will show you how to initiate the upgrade for 1.0.1-stable and 1.1-stable.

First off, shut down all slaves. Then you can continue with upgrading the master.

# Master

Navigate to the home directory of the master.

`cd /home/master-nafsdm`

Download the upgrade script.

`wget https://raw.githubusercontent.com/MrKaKisen/nafsdm/master/scripts/upgradeMaster.sh -O temp_upgrade.sh`

Make the script executable.

`chmod +x temp_upgrade.sh`

Run the script.

`./temp_upgrade.sh`

The upgrader will guide you through. Do as it says.

Once it's finished, delete the upgrade script.

`rm -rf temp_upgrade.sh`

Update your data file with the DNSSEC option (example below shows with nano).

`nano /home/master-nafsdm/data/domains.txt`

Once you're done, verify that the installation is working by running the master once.

`nafsdm-master`

# Slave
Coming soon.


