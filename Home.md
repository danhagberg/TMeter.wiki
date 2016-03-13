#Usage and Results
##Basic Usage of Timer
Although not normally used this way, these example illustrate the most basic usage of the ```Timer``` class.
### Timer start and stop with no domain values
``` java
        Timer timer = new Timer("Task1");
        TimedTask tt = new TimedTask();
        String result = tt.returnsRandomString();
        timer.stop();
        System.out.println(timer.toString());
        System.out.println(timer.toCsv());
```
Results: 
```
Task: Task1 Start: Sun Mar 13 15:57:53 PDT 2016 Elapsed (ms): 5 Elapsed (ns): 5258692
1457909873245,Task1,main,5,5258692,0,
```
