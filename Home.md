# Intro

 > The purpose of this project is to code a small data exchange program using Unix signals.

 Create a communication program - in C - in the form of a **client and server**. The server is the first one to be launched, having to display its PID after. The client will take as parameters the server **PID** and the **string** to be sent. Once the string has been received by the server, this one should display it.

 This communication should only be done using Unix signals. Only two signals can be used **SIGUSR1** and **SIGUSR2**. The executable files are named client and server.


 **Functions used in C:**

 * write
 * [signal](https://man7.org/linux/man-pages/man7/signal.7.html)
 * [sigemptyset](https://linux.die.net/man/3/sigemptyset)
 * [sigaddset](https://pubs.opengroup.org/onlinepubs/7908799/xsh/sigaddset.html)
 * [sigaction](http://manpagesfr.free.fr/man/man2/sigaction.2.html)
 * [kill](http://manpagesfr.free.fr/man/man2/kill.2.html)
 * [getpid](http://manpagesfr.free.fr/man/man2/getpid.2.html)
 * [malloc](http://manpagesfr.free.fr/man/man3/malloc.3.html)
 * [free](https://man7.org/linux/man-pages/man1/free.1.html)
 * [pause](http://manpagesfr.free.fr/man/man2/pause.2.html)
 * [sleep](http://manpagesfr.free.fr/man/man3/sleep.3.html)
 * [usleep](http://manpagesfr.free.fr/man/man3/usleep.3.html)
 * [exit](http://manpagesfr.free.fr/man/man3/exit.3.html)
