To test WMI Query performance you can use Powershell with the measure-command cmdlet.

```
PS C:\Users\Alois> Measure-Command -Expression { Get-WmiObject -query "select Eventcode,Eventtype,Logfile,Message,Sourcename,TimeGenerated,user from Win32_NTLogEvent where eventtype = 1"  }


Days              : 0
Hours             : 0
Minutes           : 0
Seconds           : 7
Milliseconds      : 381
Ticks             : 73815912
TotalDays         : 8.54350833333333E-05
TotalHours        : 0.002050442
TotalMinutes      : 0.12302652
TotalSeconds      : 7.3815912
TotalMilliseconds : 7381.5912
```

When you suspect a slow query you can let it run in Powershell and check if this was really the reson for your slow machine. 

