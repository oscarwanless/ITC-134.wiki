Processes - giving resources (cpu cycles, memory allocation, disk) to a set of commands so that the computer can execute and move.

top - see all processes running and what kind of resources they are using

(press q) - exits the processes view

su - access root

kill (pid) - kills a process

renice (value) -p (PID)

Whats in the top command?

PID: Process ID

User: User permissions and restrictions

PR: Priority (-20 to +20)

NI: Nice value goes up, priority goes down.

```
student@mysql-debian:~$ ps aux | grep term
student   5257  0.1  0.6 411856 27408 ?        RNl  12:54   0:02 /usr/lib/gnome-terminal/gnome-terminal-server
 |         |
 |         |
 |         |---PID
 |---User 
```

processes