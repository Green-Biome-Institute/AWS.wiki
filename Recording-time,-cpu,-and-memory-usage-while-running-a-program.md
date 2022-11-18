Using bash functions we can write a script that runs a program while in parallel recording information about the system (our EC2 instance). The main reason for this in the context of our work is that many bioinformatics programs require quite a bit of memory. They also can be multithreaded across multiple CPU cores. Since all of the work we do in the cloud must be paid for, we should have a desire to optimize performance in order to pay the least amount possible! To do this, we need to know what is happening with our system while these softwares are running.


For example, we do lots of de novo genome assembly. The length of time and amount of memory an assembly takes is dependent on many factors - these range from biological factors including genome size, sequencing coverage, repetitive content, etc. to non-biological factors like the type of software used (ABySS vs SOAPdenovo2, for example) and how many CPU cores are available. While we cannot get exact measurements on these biological factors, we can do estimations of them. Then, if we do a handful of assemblies while measuring the CPU and memory usage in the background, we can correlate between these and the biological factors and create some general predictions about how much memory or time is required for our next assemblies, aiming to allow us to minimize the EC2 instance size required and therefor the total cost of the analysis.


With that context, let's jump in. 

I am using a program called `dstat` to output the current CPU and Memory usage along with the current time. This software is no longer being supported so it requires an extra step while setting up:

`sudo apt install dstat`

Then, edit the following lines (I found this [here](https://bugs.launchpad.net/ubuntu/+source/dstat/+bug/1905665)):
Edit /usr/bin/dstat and change lines 547 and 552

Change line 547 to:
```
   if isinstance(self.val[name], (tuple, list)):
```
Change line 552 to:
```
   elif isinstance(self.val[name], str):
```


To do this, we will need to set up a bash script with two functions. One will be for the software you want to run and one will be for the monitoring. 

```



```

