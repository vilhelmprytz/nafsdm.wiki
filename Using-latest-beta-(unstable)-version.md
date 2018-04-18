# How to use the latest version of nafsdm (unstable)

Before you start, please be aware of that most features of the development branch are COMPLETELY untested and SHOULD NEVER be used in a production environment.

This feature is only available on versions AFTER **1.2-stable**, but it's available for both master and development.

### Master setup

Open up the file /home/master-nafsdm/pythondaemon/dev_github_branch.txt.

`nano /home/master-nafsdm/pythondaemon/dev_github_branch.txt`

Type in `development` and save the file by hitting `CTRL + X` and then `Y`.

Run the daemon to make it initiate an update.

`nafsdm-master`

### Slave setup

Open up the file /home/slave-nafsdm/pythondaemon/dev_github_branch.txt.

`nano /home/slave-nafsdm/pythondaemon/dev_github_branch.txt`

Type in `development` and save the file by hitting `CTRL + X` and then `Y`.

Restart the daemon to make it initiate the update.

`nafscli restart` (nafscli works on versions after 1.2.5-stable)