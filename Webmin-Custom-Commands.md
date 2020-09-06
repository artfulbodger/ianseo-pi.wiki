## WA Timing Service Control

Command file
``` batch
sudo systemctl $action Timing.service
Timing System
root 0 1 0 0 0 0 0 -
action:9:printf "start\nstop" |:0,1:Start or stop
```