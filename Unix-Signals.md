# Unix Signals

 > Signals: various  notifications sent to a **process** in order to notify it of various "important" events.
 By nature they interrupt whatever the process is doing and force it to handle them immediately.

 Each signal has an integer that represents it, as well as a symbolic name. By using the command `kill -l` it's possible to list signals supported by the system.


 
 |Signal Name|Signal Number|Description|
 |-----------|-------------|-----------|
 |SIGHUP|1|Hang up detected on controlling terminal or death of controlling process|
 |SIGINT|2|Issued if the user sends an interrupt signal (Ctrl + C)|
 |SIGQUIT|3|Issued if the user sends a quit signal (Ctrl + D)|
 |SIGFPE|8|Issued if an illegal mathematical operation is attempted|
 |SIGKILL|9|If a process gets this signal it must quit immediately and will not perform any clean-up operations|
 |SIGUSR1|10|User defined signal 1|
 |SIGUSR2|12|User defined signal 2|
 |SIGALRM|14|Alarm clock signal (used for timers)|
 |SIGTERM|15|Software termination signal (sent by kill by default)|

## Sending Signals to Processes
  The most common way of sending signals to processes is using the keyboard. There are certain key presses that are interpreted by the system as requests to send signals to the process with which we are interacting: **Ctrl-C**, **Ctrl-D**, **Ctrl-Z**.

  Another way of sending signals to processes is done using various commands, usually internal to the shell: `kill`, `fg`.

 A third way of sending signals to processes is by using the kill system call. This is the normal way of sending a signal from one process to another. This system call is also used by the `kill` command or by the `fg` command. 

```c
 #include <unistd.h>    
 #include <sys/types.h>
 #include <signal.h>

 int main(void)
 {
     pid_t my_pid;
     
     my_pid = getpid();
     kill(my_pid, SIGSTOP);
     return (0);
 }
```
 This example program causes a process to suspend its own execution by sending itself the STOP signal.

### Links

 * [Introduction To Unix Signals Programming](http://www.cs.kent.edu/~ruttan/sysprog/lectures/signals.html)
 * [Unix Signals and Traps](https://www.tutorialspoint.com/unix/unix-signals-traps.htm)
 * [man 7 signal](https://www.man7.org/linux/man-pages/man7/signal.7.html) 