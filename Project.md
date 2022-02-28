## 1st Step: make server receive a signal from client

 In **Minitalk** there are two processes/programs: the client and the server. What the project consists of is the communication between both processes. More precisely the **client** process sends a message - string - to the process whose ID was given as a parameter - **server**.

 The first logical step I took while doing the project was to make the first "connection" between both programs. So I made client send a signal to server - SIGUSR1 - by using the **kill()** command.
 
 By using the function **getpid()** I managed to get the process ID of the server program I want to send a signal to. This is what happens when you execute **server**:

 ```
 ➜  Minitalk git:(main) ✗ ./server 
 PID: 12750 


 ```
 The client will then receive the server's PID and by using the **kill()** command will send a signal - SIGUSR1 - to the server. You execute client like this:
 ```
 ➜  Minitalk git:(main) ✗ ./client 12750
 ```
 Then just like that the server receives a signal and outputs a message to the shell

 ```
 ➜  Minitalk git:(main) ✗ ./server 
 PID: 12750
 signal 10 received.


 ```
 What happens is that the client.c file uses **signal()** and when it receives SIGUSR1 it sends it to a function called **handler_sigusr1** that outputs a success message. The server program then continues running, waiting for more SIGUSR1 signals until the user stops it - **Ctrl + C**.

 If instead of a infinite while loop the program used the **pause()** function. After receiving and handling the signal the server would terminate on its own.

 CODE:
 ```c
 // client.c
 int	main(int argc, char *argv[])
 {
	int	pid;

	if (argc != 2)
	{
		printf("client: invalid arguments\n");
		exit(EXIT_FAILURE);
	}
	pid = atoi(argv[1]);
	kill(pid, SIGUSR1);
	return (0);
 }
 ```

 ```c
 // server.c
 void	handler_sigusr1(int signum)
 {
	printf("signal %d received.\n", signum);
 }

 int	main(void)
 {
	pid_t	pid;

	pid = getpid();
	printf("PID: %d\n", pid);
	signal(SIGUSR1, handler_sigusr1);
	while (1)
		pause();
 }
 ```

## 2nd Step: Convert ASCII character to Binary character

 ASCII stands for _American Standard Code for Information Interchange_ and its a way to represent text in a computer. The ASCII table represents all the 127 ASCII characters and their values. That means that every character is represented by a number.

 The way two programs can communicate via signals - more precisely **SIGUSR1** and **SIGUSR2** - is to make them represent a **binary value** each. In this case we consider that SIGUSR1 represents 1 and SIGUSR2 represents 0. So when we send a SIGUSR1 signal we are sending 1 to server and by sending a SIGUSR2 signal we are sending 0. 

 This second step is focused on getting all the bits from a character - 8 bits in ASCII - this means that **server** will need to receive 8 signals from **client** for every ASCII character.

 > The character **a** is represented by the number 97 in the ASCII table. 
 >
 > In binary 97 is **01100001**.

 The big question here is how to get the character's bits one by one. We get them by using Bitwise Operators. More precisely `>>` and `&`.

 > The **SHIFT RIGHT** (>>) operator moves the bits to the right, discards the far right bit, and assigns the leftmost bit a value of 0.
 >
 > 10000000 >> 1 = 01000000 [128 >> 1 = 64]
 >
 > 10000000 >> 2 = 00100000 [128 >> 2 = 32]

 > The **AND** (&) operator compares two bits and generates a result of 1 if both bits are 1. Otherwise it returns 0.
 >
 > 01100001 & 01000000 = 01000000 [97 & 64 = 64]
 >
 > 01100001 & 10000000 = 00000000 [97 & 128 = 0]

 The logic of the program is very simple:

 * By using the number **128** we get a binary number that has one **1** at the leftmost bit and then only **0** (10000000). We then compare - by using the `&` operator - 128 with the number associated to the character we want client to send to server.
 * This operator will return a **0** if the first bit of that character is zero, and it will return **128** if the first bit is one.
 * Then the program will no longer use 128. Instead it will use the number **64** (128 `>>` 1 = 64). The number 64 is mostly **0**, save the second leftmost bit that is **1** (01000000). This will enable the program to get the character's second leftmost bit value.
 
 The code is something like this: 

 ```c
 int	main(int argc, char **argv)
 {
	int		i;
	int		bitshift;
	char	word;

	if (argc != 2)
		return (1);
	word = argv[1][0];
	bitshift = -1;
	printf("%c[%d]: ", word, word);
	while (++bitshift < 8)
	{
		if (word & 0x80 >> bitshift)
			printf("1");
		else
			printf("0");
	}
	printf("\n");
	return (0);
 }
 ```

 **Desired Output:** CHARACTER[ASCII_CODE]: BINARY

 ```
 ➜  Minitalk git:(main) ✗ gcc converting.c && ./a.out a
 a[97]: 01100001
 ➜  Minitalk git:(main) ✗ gcc converting.c && ./a.out c
 c[99]: 01100011
 ```

 Focusing on the project I tried to make it simple at first and just make sure `server` was receiving the right bits from `client`:

 ```
 ➜  Minitalk git:(main) ✗ ./server 
 PID: 7489


 ```

 ```
 ➜  Minitalk git:(main) ✗ ./client 7489 a
 ```

 ```
 ➜  Minitalk git:(main) ✗ ./server 
 PID: 7489
 10011110

 ```


 CODE:
 ```c
 // server.c
 void	handler_sigusr2(int signum)
 {
	(void)signum;
	printf("0");
 }

 void	handler_sigusr1(int signum)
 {
	(void)signum;
	printf("1");
 }

 int	main(void)
 {
	pid_t	pid;

	pid = getpid();
	printf("PID: %d\n", pid);
	signal(SIGUSR1, handler_sigusr1);
	signal(SIGUSR2, handler_sigusr2);
	while (1)
		pause();
 }
 ```

 ```c
 // client.c
 void	send_signals(char *message, int pid)
 {
	int	i;
	int	shift;

	shift = -1;
	i = 0;
	while (message[i])
	{
		while (++shift < 8)
		{
			if (message[i] & 0x80 >>shift)
				kill(pid, SIGUSR2);
			else
				kill(pid, SIGUSR1);
			usleep(3);
		}
		i++;
	}
 }

 int	main(int argc, char *argv[])
 {
	int		pid;

	if (argc != 3)
	{
		printf("client: invalid arguments\n");
		printf("\tcorrect format [./%s SERVER_PID MESSAGE\n]", argv[0]);
		exit(EXIT_FAILURE);
	}
	pid = atoi(argv[1]);
	send_signals(argv[2], pid);
	return (0);
 }

 ```

## 3rd Step: Convert Binary character to ASCII character

 Now that `client` can send several signals to `server`, and now that `client` is able to decide whether to send a SIGUSR1 or SIGUSR2 signal depending on the bit value of the character it wants to send. It's up to the `server` program to convert those signals back to an ASCII character.

 This third step focuses on just that. By using the `^` and the `|` operators, the program is able to convert the signals to a character.

 > The **OR** (|) operator compares two bits and generates a result of 1 if the bits are complementary. Otherwise it returns 0. 
 >
 > 10000000 | 11111111 = 11111111 [128 | 255 = 255]
 >
 > 01000000 | 10000000 = 00000000 [64 | 128 = 0]

 > The **EXCLUSIVE-OR** (^) operator compares two bits and generates a result of 0 if the bits are complementary. Otherwise it returns 0. 
 >
 > 10000000 ^ 11111111 = 01111111 [128 ^ 255 = 127]
 >
 > 01000000 ^ 11111111 = 10111111 [64 ^ 255 = 191]

 In Step 2, an ASCII character is converted to signals. In this step, signals are turned into an ASCII character. This program is somehow the reverse logic of the previous step:
 * Instead of starting a character with the value **0**. The program initiates that character to the number **0xFF** - which is 255 in decimal. This number is the maximum possible value 8 bits can have (11111111 in binary).
 * Then when server receives a signal from client, the function `handler_sigusr()` is called. This function works with two static variables one **int**, that represents the number of bits, and one **char** that is the character whose bits server is receiving.
 * If the signal client sent server is SIGUSR1 - that represents 0 for client - then the program uses the **^** operator. If the signal was instead SIGUSR2 - representing 1 - the used operator would be **|**.
 * So when the program compares the first letfmost bit - again it'll use 128 for that - this would happen:
     * if 0 - **SIGUSR1** - was sent by client: c = c ^ (0x80 >> 0) -> c = 255 ^ (128) = 127 -> 11111111 ^ 10000000 = 01111111 (0 at the leftmost bit)
     * if 1 - **SIGUSR2** - was sent by client: c = c | (0x80 >> 0) -> c = 255 | (128) = 255 -> 11111111 | 10000000 = 11111111 (1 at the leftmost bit)

 Because I wanted to start simple, I just made **client** send - and **server** receive - one character at once: 

 ```
 ➜  Minitalk git:(main) ✗ ./server 
 PID: 9375

 ```

 ```
➜  Minitalk git:(main) ✗ ./client 9375 H
➜  Minitalk git:(main) ✗ ./client 9375 e
➜  Minitalk git:(main) ✗ ./client 9375 l
➜  Minitalk git:(main) ✗ ./client 9375 l
➜  Minitalk git:(main) ✗ ./client 9375 o
➜  Minitalk git:(main) ✗ ./client 9375 " "
➜  Minitalk git:(main) ✗ ./client 9375 W  
➜  Minitalk git:(main) ✗ ./client 9375 o
➜  Minitalk git:(main) ✗ ./client 9375 r
➜  Minitalk git:(main) ✗ ./client 9375 l
➜  Minitalk git:(main) ✗ ./client 9375 d
➜  Minitalk git:(main) ✗ ./client 9375 ! 
 ```

 ```
 ➜  Minitalk git:(main) ✗ ./server 
PID: 9375
01001000-> H
01100101-> e
01101100-> l
01101100-> l
01101111-> o
00100000->  
01010111-> W
01101111-> o
01110010-> r
01101100-> l
01100100-> d
00100001-> !


 ```

 CODE:

 ```c
 // client.c
 void	send_signals(char *message, int pid)
 {
	int	i;
	int	shift;

	shift = -1;
	i = 0;
	while (message[i])
	{
		while (++shift < 8)
		{
			if (message[i] & (0x80 >> shift))
			{
				if (kill(pid, SIGUSR2) == -1)
					exit(1);
			}
			else
			{
				if (kill(pid, SIGUSR1) == -1)
					exit (1);
			}
			usleep(3);
		}
		i++;
	}
 }

 int	main(int argc, char *argv[])
 {
	int		pid;

	if (argc != 3)
	{
		printf("client: invalid arguments\n");
		printf("\tcorrect format [./%s SERVER_PID MESSAGE\n]", argv[0]);
		exit(EXIT_FAILURE);
	}
	pid = atoi(argv[1]);
	send_signals(argv[2], pid);
	return (0);
 }
 ```

 ```c
 // server.c
 void	handler_sigusr(int signum)
 {
	static char	c = 0xFF;
	static int	bits = 0;

	if (signum == SIGUSR1)
	{
		printf("0");
		c ^= 0x80 >> bits;
	}
	else if (signum == SIGUSR2)
	{
		printf("1");
		c |= 0x80 >> bits;
	}
	bits++;
	if (bits == 8)
	{
		printf("-> %c\n", c);
		bits = 0;
		c = 0xFF;
	}
 }

 int	main(void)
 {
	pid_t		pid;

	pid = getpid();
	printf("PID: %d\n", pid);
	signal(SIGUSR1, handler_sigusr);
	signal(SIGUSR2, handler_sigusr);
	while (1)
		pause();
 }
 ```
## 4th Step: Sending a string from client to server

 This is the final step of the project. In this step I made `client` send a string to `server` and waiting for confirmation.

 To better explain Minitalk:
 * **client** will send a signal - represeting the first bit of the string it wants to send - to **server**.
 * **server** will receive the signal and start creating the first character of the string
 * **server** will then send SIGUSR1 to **client** confirming it received it's signal.
 * when **client** receives the confirmation, sends another signal - the second bit of the string.
 * This will happen until **client** sends 8 signals to **server**, with **server** confirming to receive them every time.
 * After receiving the 8 signals **server** will have the first character of the string. This will happen until all characters of the string are sent.
 * After receiving 8 bits representing the null character (00000000) **server** will have received the full string.
 * **server** will send SIGUSR1 to **client** confirming that the whole string was successfully sent and wait for another string to be sent from a different **client**.
 * **client**'s process will finish.
 * If an error occurs in server, client will receive a SIGUSR2 signal, and terminate the process.

 Program:

```
 ➜  Minitalk git:(main) ✗ ./server 
PID: 25928


```

```
➜  Minitalk git:(main) ✗ ./client 25928 "Hello World, this is Minitalk!"
client: operation successful.
```

```
➜  Minitalk git:(main) ✗ ./server 
PID: 25928
Hello World, this is Minitalk
server: operation successful.

```

 [CODE](https://github.com/zrdouane/minitalk)


# Links

 * [Bitwise Operators Calculator](http://convertalot.com/bitwise_operators.html)
 * [Text to binary Convertion](https://www.rapidtables.com/convert/number/ascii-to-binary.html)
 * [Decimal to binary Convertion](https://www.rapidtables.com/convert/number/decimal-to-binary.html)