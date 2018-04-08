## Install `git-svn`
For Debian/Ubuntu users:
```shell
sudo apt install git-svn
```

## Clone the MOOS-IvP `svn` repo
We are only using the commits starting from `r7790`:
```shell
git svn clone -s -r7790:HEAD https://oceanai.mit.edu/svn/moos-ivp-aro/ -t releases moos-ivp
```

## Setup GitHub as a new remote
We will name it `github`
```shell
git remote add github git@github.com:moos-ivp/svn-mirror.git
```

## Create and install Deploy keys
To allow the remote server to push to GitHub, we need to add 'Deploy Keys':
1. create an ssh key on the server:
```shell
ssh-keygen
```
2. copy the ssh key `.ssh/id_rsa.pub` to repository Settings -> Deploy Keys, (enable write access).