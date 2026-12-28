# Day 9

```text
Cron Jobs in Linux 
Automating repetitive task using system scheduler 

Cron 
time basaed job scheduler that run on most unix like system

Automation : remove manaul repetation
Security : schedule integrity checks / scans
Operations : automate monitoring checks 

cron syntax 
crontab - l : show any crontab list
crontab - e : edit the same list 

Cron Job 
schedule command or script entry in crontab / schedule expression with executable commands

Example : daily backup at 7:00am / Hourly log clean up

* * * * * : cron syntax command 
1st * : Minute ( 0 - 59 )
2nd * : Hour ( 0 - 23 )
3rd * : Day of Month ( 1 - 31 )
4th * : Month ( 1 - 12 )
5th * : Day of Week ( 0 - 7 )
```

## Screenshots

![vim task](vim%20task.png)

![cron task attempt](cron%20task%20attempt.png)
