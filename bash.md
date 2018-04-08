## create a bash script for automatic updates
1. In the `$HOME` directory, create a script `update-moos-ivp.sh`
```shell
touch update-moos-ivp.sh
```
2. Add the following lines:
```bash
#!/usr/bin/env bash

# cd to moos-ivp directory
cd $HOME/moos-ivp
# get the latest commits from oceanai svn server
git svn rebase
# push the updates to the github mirror
git push github master
```
3. make it executable
```shell
chmod +x update-moos-ivp.sh
```