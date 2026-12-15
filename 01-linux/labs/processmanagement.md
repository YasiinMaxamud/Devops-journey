# Exercise: Start, Find and Kill a Background Process

Commands:
```bash
sleep 100 &
kill 1311
ps -p 1311
```

Explanation:
- `sleep 100 &` starts a process that waits for 100 seconds. The `&` runs it in the background and prints its PID
- `kill 1311` asks the process with PID 1311 to stop
- `ps -p 1311` checks if that PID is still running

Result:
```
~ % sleep 100 &
[1] 1311
 ~ % kill 1311
[1]  + terminated  sleep 100
 ~ % ps -p 1311
    PID TTY          TIME CMD
```
- `[1]` is the job number and `1311` is the PID
- `terminated` means the process was stopped before it finished
- `ps -p 1311` only shows the headings, so the process is gone

What I learned: & runs a process in the background and gives me its PID, which I can use with kill to stop it.
