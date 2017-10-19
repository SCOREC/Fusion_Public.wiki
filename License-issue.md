
## Problem

Most SimModSuite errors will show in terminal below.
```
terminate called after throwing an instance of 'SimError*'
```

Then, please find `xgc_sim.log` and see the last error messages.
```
Warning: Communications error with license server (-17)
Connection refused at server (-111): geomsim_core
```

## Solution

**rlmutil**

Under /usr/pppl/Simmetrix directory, there is a file 'rlmutil', which is a tool to examine the SimModSuite license server.

Past e-mail from Prentice@PPPL.

```
2017-07-20 17:08:17 EDT - Prentice Bisbal Additional comments
From the command line: 
 
$ /usr/pppl/Simmetrix/rlmutil rlmstat 
rlmutil v10.0
Copyright (C) 2006-2013, Reprise Software, Inc. All rights reserved.
 
rlm status on v-cluster01.pppl.gov (port 2800), up 227d 23:57:15
rlm software version v10.0 (build:2)
rlm comm version: v1.2
Startup time: Sun Dec 4 15:43:36 2016
Todays Statistics (16:40:44), init time: Thu Jul 20 00:00:07 2017
Recent Statistics (00:24:44), init time: Thu Jul 20 16:16:07 2017
 
Recent Stats Todays Stats Total Stats
00:24:44 16:40:44 227d 23:57:15
Messages: 15 (0/sec) 66 (0/sec) 1022 (0/sec)
Connections: 9 (0/sec) 60 (0/sec) 1016 (0/sec)
 
--------- ISV servers ----------
Name Port Running Restarts
simmetrix 36327 Yes 0
[pbisbal@v-cluster01 init.d]$ /usr/pppl/Simmetrix/rlmutil rlmstat -a 
rlmutil v10.0
Copyright (C) 2006-2013, Reprise Software, Inc. All rights reserved.
 
rlm status on v-cluster01.pppl.gov (port 2800), up 227d 23:57:22
rlm software version v10.0 (build:2)
rlm comm version: v1.2
Startup time: Sun Dec 4 15:43:36 2016
Todays Statistics (16:40:51), init time: Thu Jul 20 00:00:07 2017
Recent Statistics (00:24:51), init time: Thu Jul 20 16:16:07 2017
 
Recent Stats Todays Stats Total Stats
00:24:51 16:40:51 227d 23:57:22
Messages: 17 (0/sec) 68 (0/sec) 1024 (0/sec)
Connections: 10 (0/sec) 61 (0/sec) 1017 (0/sec)
 
--------- ISV servers ----------
Name Port Running Restarts
simmetrix 36327 Yes 0
 
------------------------
 
simmetrix ISV server status on v-cluster01.pppl.gov (port 36327), up 227d 23:57:22
simmetrix software version v10.0 (build: 2)
simmetrix comm version: v1.2
simmetrix Debug log filename: <stdout>
simmetrix Report log filename: <stdout>
Startup time: Sun Dec 4 15:43:36 2016
Todays Statistics (16:40:51), init time: Thu Jul 20 00:00:07 2017
Recent Statistics (00:24:52), init time: Thu Jul 20 16:16:06 2017
 
Recent Stats Todays Stats Total Stats
00:24:52 16:40:51 227d 23:57:22
Messages: 12 (0/sec) 167 (0/sec) 9623 (0/sec)
Connections: 6 (0/sec) 58 (0/sec) 1241 (0/sec)
Checkouts: 0 (0/sec) 0 (0/sec) 2908 (0/sec)
Denials: 0 (0/sec) 51 (0/sec) 1048 (0/sec)
Removals: 0 (0/sec) 0 (0/sec) 0 (0/sec)
 
------------------------
 
simmetrix license pool status on v-cluster01.pppl.gov (port 36327)
 
simmodeler_core v6.0 hostid: ANY
count: 1, # reservations: 0, inuse: 0, exp: 15-mar-2018
obsolete: 0, min_remove: 120, transactions: 20
simmodeler_meshadv v6.0 hostid: ANY
count: 1, # reservations: 0, inuse: 0, exp: 15-mar-2018
obsolete: 0, min_remove: 120, transactions: 16
geomsim_core v11.0 hostid: ANY
count: 1, # reservations: 0, inuse: 1, exp: 15-mar-2018
obsolete: 0, min_remove: 120, transactions: 317
meshsim_surface v11.0 hostid: ANY
count: 1, # reservations: 0, inuse: 1, exp: 15-mar-2018
obsolete: 0, min_remove: 120, transactions: 226
meshsim_volume v11.0 hostid: ANY
count: 1, # reservations: 0, inuse: 0, exp: 15-mar-2018
obsolete: 0, min_remove: 120, transactions: 0
geomsim_adv v11.0 hostid: ANY
count: 1, # reservations: 0, inuse: 1, exp: 15-mar-2018
obsolete: 0, min_remove: 120, transactions: 246
meshsim_adapt v11.0 hostid: ANY
count: 1, # reservations: 0, inuse: 1, exp: 15-mar-2018
obsolete: 0, min_remove: 120, transactions: 226
meshsim_adv v11.0 hostid: ANY
count: 1, # reservations: 0, inuse: 1, exp: 15-mar-2018
obsolete: 0, min_remove: 120, transactions: 226
 
------------------------
 
simmetrix license usage status on v-cluster01.pppl.gov (port 36327)
 
geomsim_core v11.0: <ID>@sunfire02.pppl.gov 1/0 at 07/19 19:39 (handle: 49)
meshsim_surface v11.0: <ID>@sunfire02.pppl.gov 1/0 at 07/19 19:39 (handle: d2)
geomsim_adv v11.0: <ID>@sunfire02.pppl.gov 1/0 at 07/19 19:39 (handle: 1ef)
meshsim_adapt v11.0: <ID>@sunfire02.pppl.gov 1/0 at 07/19 19:39 (handle: 128)
meshsim_adv v11.0: <ID>@sunfire02.pppl.gov 1/0 at 07/19 19:39 (handle: 16b)
 
Prentice

```

In the above example, 
```
count: 1, # reservations: 0, inuse: 1, exp: 15-mar-2018
obsolete: 0, min_remove: 120, transactions: 317
meshsim_surface v11.0 hostid: ANY
count: 1, # reservations: 0, inuse: 1, exp: 15-mar-2018
obsolete: 0, min_remove: 120, transactions: 226
meshsim_volume v11.0 hostid: ANY
```
shows `inuse` is 1, which means the number of license for `meshsim_surface` and `meshsim_volume` is 1, respectively.
And last message in the example shows who are currently using it.

```
simmetrix license usage status on v-cluster01.pppl.gov (port 36327)
 
geomsim_core v11.0: <ID>@sunfire02.pppl.gov 1/0 at 07/19 19:39 (handle: 49)
meshsim_surface v11.0: <ID>@sunfire02.pppl.gov 1/0 at 07/19 19:39 (handle: d2)
geomsim_adv v11.0: <ID>@sunfire02.pppl.gov 1/0 at 07/19 19:39 (handle: 1ef)
meshsim_adapt v11.0: <ID>@sunfire02.pppl.gov 1/0 at 07/19 19:39 (handle: 128)
meshsim_adv v11.0: <ID>@sunfire02.pppl.gov 1/0 at 07/19 19:39 (handle: 16b)
```
You can see `<ID>` which will be a user ID who owns the license at the time, and `sunfire02` is the cluster the Simmetrix license is being used. In order to use the license, the user should kill the process on the cluster if it turns out the process is a zombie.