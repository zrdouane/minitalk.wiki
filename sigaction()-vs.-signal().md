The **signal()** function does not (necessarily) block other signals from arriving while the current handler is executing; the **sigaction()** function can block other signals until the current handler returns.

 [read more ...](https://stackoverflow.com/questions/231912/what-is-the-difference-between-sigaction-and-signal)