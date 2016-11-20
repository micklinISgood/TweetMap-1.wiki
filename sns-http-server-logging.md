### create `sns-log` & start screen with -L
```java
[ec2-user@ip-172-31-44-87 ~]$ mkdir sns-log
[ec2-user@ip-172-31-44-87 ~]$ cd sns-log/
[ec2-user@ip-172-31-44-87 sns-log]$ screen -L
```

### cd `sns-http` & start server.py @port:5000
```java
[ec2-user@ip-172-31-44-87 sns-log]$ cd ~/TweetMap-1/sns-http/
[ec2-user@ip-172-31-44-87 sns-http]$ python server.py 
 * Running on http://0.0.0.0:5000/ (Press CTRL+C to quit)
 * Restarting with stat
 * Debugger is active!
 * Debugger pin code: 996-877-126
```
##`Ctrl+a +d`
[detached]
### check screenlog.0
```java
[ec2-user@ip-172-31-44-87 sns-log]$ ll
total 4
-rw-rw-r-- 1 ec2-user ec2-user 354 Nov 20 16:22 screenlog.0
[ec2-user@ip-172-31-44-87 sns-log]$ cat screenlog.0 
[ec2-user@ip-172-31-44-87 sns-log]$ cd ~/TweetMap-1/sns-http/
[ec2-user@ip-172-31-44-87 sns-http]$ python server.py 
 * Running on http://0.0.0.0:5000/ (Press CTRL+C to quit)
 * Restarting with stat
 * Debugger is active!
 * Debugger pin code: 996-877-126
[ec2-user@ip-172-31-44-87 sns-log]$ 
```