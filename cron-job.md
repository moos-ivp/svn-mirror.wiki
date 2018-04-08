## Create a daily cron job to sync the repos
1. edit the cron tab:
```shell
crontab -e
```

2. add this line:
```shell 
0   0  *   *   *     $HOME/update-moos-ivp.sh
```

Now at midnight, everyday, this cronjob will fetch new commits and sync the `svn-mirror`.