**1  Launch this command, then Record its Job ID **
cat /dev/zero > /dev/null &

Output : **[1] 4135**

verified using: jobs -l



**2 Use a single command to display detailed information about this process. **

ps -fp 4135


**3 Save the full output of this command to a file named process_info.txt **

ps -fp 4135 > process_info.txt


**4 Change the priority of this cat process between 10 and 15 **

renice 10 -p 4135

Output: **4135 (process ID) old priority 0, new priority 10**


**5 Verify the change by displaying the process's new niceness value. Append this verification output to process_info.txt**
ps -o pid,ni,comm -p 4135

Output: **PID  NI COMMAND**
       **4135  10   cat**


Append the verification using: 
   ps -o pid,ni,comm -p 4135 >> process_info.txt




**6 Terminate the original cat /dev/zero > /dev/null process using its PID**

1- kill 4135
2- [1]+ Terminated cat /dev/zero > /dev/null



**7 Verify the process is no longer running.**
ps -p 4135
jobs
