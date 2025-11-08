<h1>Environment Variable and Set-UID Lab</h1>
<h2>Task 1: Manipulating Environment Variables</h2>

Objective: Use Bash to view, create, export and remove environment variables.
Commands:
- printenv or env - list all environment variables.
- printenv PWD or env | grep PWD - show a specific variable’s value.
- export NAME=value - set and export a variable so child processes inherit it.
- unset NAME - remove a variable from the current shell environment.
<figure>
<img src=images/t1.png >
<figcaption><strong>Figure :</strong> Printenv demo</figcaption>
</figure>


<h2>Task 2: Passing Environment Variables from Parent Process to Child Process</h2>

Objective:
To observe whether a child process created with fork() inherits the environment variables of its parent process.

Step 1:
Compiling and ran the given program myprintenv.c. Only the child process printed its environment variables.
<figure>
<img src=images/t2s1.png >
<figcaption><strong>Figure :</strong>Task 2 Step 1</figcaption>
</figure>

 
Step 2: Commented out the printenv() in the child section and uncommented it in the parent section. Then recompiled and ran. Now, only the parent process printed its environment variables.

<figure>
<img src=images/t2s2.png>
<figcaption><strong>Figure :</strong>Task 2 Step 2</figcaption>
</figure>

Step 3: Comparing both outputs:
diff file1 file2 - Result: No difference between the two files.

<figure>
<img src=images/t2s3.png>
<figcaption><strong>Figure :</strong>Task 2 Step 3</figcaption>
</figure>

Conclusion:
The environment variables of the parent process are inherited by the child process created using fork(). This shows that the child process starts with a duplicate copy of the parent’s environment table, confirming that environment variables are part of the inherited process state.

<h2>Task 3: Environment Variables and execve()</h2>

Objective:
To understand how environment variables behave when a new program is executed using the execve() system call, and to observe whether they are inherited by the new program.

Step 1:
Compiled and ran the provided program myenv.c. The program executed, but since the execve() call used a NULL environment. No environment variables were displayed.
<figure>
<img src=images/t3s1.png>
<figcaption><strong>Figure :</strong>Task 3 Step 1</figcaption>
</figure>
Step 2:
Modified the line to execve("/usr/bin/env", argv, environ);
This time, the /usr/bin/env command printed all the environment variables, just like when running env directly from the shell.
<figure>
<img src=images/t3s2.png>
<figcaption><strong>Figure :</strong>Task 3 Step 2</figcaption>
</figure>

Conclusion:
The new program executed by execve() does not automatically inherit the parent’s environment variables unless they are explicitly passed as the third argument.
If NULL is provided, the new process starts with an empty environment; if the parent’s environ is passed, the environment variables are inherited.

<h2>Task 4: Environment Variables and system()</h2>

Objective:
To examine how environment variables are handled when executing a new program using the system() function.

Observation:
The output displayed the full list of environment variables, the same as when running the env command directly from the shell.
This shows that system() inherits and passes the caller’s environment to the new process.
<figure>
<img src=images/t4.png>
<figcaption><strong>Figure :</strong>Task 4</figcaption>
</figure>

Explanation:
The system() function internally runs: /bin/sh -c "command" and uses execl() (which eventually calls execve()), passing the current environment array (environ) to /bin/sh.
Therefore, the environment variables of the calling process are automatically inherited by the shell and by any command it executes.

Conclusion:
Programs executed through system() inherit the environment variables of the calling process, because system() launches a new shell (/bin/sh) with the parent’s environment already passed to it.

<h2>Task 5: Environment Variable and Set-UID Programs</h2>
Step 1 and Step 2:
<figure>
<img src=images/t5s1.png>
<figcaption><strong>Figure :</strong>Task 5 Step 1 and Step 2</figcaption>
</figure>




Step 3: Concluding some enviroment variables are inherited by the process SET-UID.However the variable LD_LIBRARY_PATH wasn't.

<figure>
<img src=images/t5s3.png>
<figcaption><strong>Figure :</strong>Task 5 Step 3</figcaption>
</figure>


<h2>Task 6: The PATH Environment Variable and Set-UID Programs</h2>
Step1: Compile victim and make victim SUID root
<img src=images/t6s3.png>
<figcaption><strong>Figure :</strong>Task 6 Step 1</figcaption>
<br>

Step2: Point /bin/sh to a shell without the dash protection zsh
<img src=images/t6s2.png>
<figcaption><strong>Figure :</strong>Task 6 Step 2</figcaption>
<br>

Step3: Put the directory first in PATH,
create the malicious ls and make it executable
<img src=images/t6s1.png>
<figcaption><strong>Figure :</strong>Task 6 Step 3</figcaption>
<br>
Conclusion: When running task6 (which calls system("ls")), the shell looked up ls via PATH and executed my script instead of /bin/ls. /tmp/pwned contains id output showing euid=0 (effective UID root), demonstrating that executing system() with a relative command name can let user-controlled PATH cause code execution with the program owner’s privileges. Modern systems mitigate this by using shells that drop privileges in Set-UID contexts.

<h2>Task 8: Invoking External Programs Using system() versus execve()</h2>
Step 1: We can comprise system integrity because of the system() function. This function passes the constructed string to the shell, so any shell metacharacters in the argument filename are interpreted. That allows the injection of shell commands which will run with the program’s effective UID, that’s root because of the SET-UID.

<figure>
<img src=images/t8s1.png>
<figcaption><strong>Figure :</strong>Task 8 Step 1</figcaption>
</figure>


<figure>
<img src=images/t8s12.png>
<figcaption><strong>Figure :</strong>Task 8 Step 1 Part 2</figcaption>
</figure>


Step 2 : This shows that the attack on Step 1 doesnt work because the execve() doesnt not invoke a shell, it doesnt interpret the character “;” , instead it passes the argument  “tmp.txt ; rm test_file.txt” to cat preventing the attack.
<figure>
<img src=images/t8s3.png>
<figcaption><strong>Figure :</strong>Task 8 Step 3</figcaption>
</figure>

Conclusion: Created a file owned by root with permissions 600. We compiled catall.c using the system() call, changed the executable’s owner to root and set the SUID bit (4755). As the unprivileged user seed, we ran the program with an argument containing shell metacharacters: ./catall "/tmp/doesnotexist; /bin/rm -f ./root_file". This caused root_file to be deleted.
This happened because system() builds a command string and passes it to /bin/sh -c ...; the shell parsed the metacharacters and executed the injected rm -f ./root_file with the program’s elevated privileges. The root cause is that system() invokes a shell that interprets metacharacters, whereas execve() executes the target program directly and does not perform shell parsing, so it is not vulnerable to this type of command injection.



<h2>Task 9: Capability Leaking</h2>
<h3>Enviroment preparation</h3>
    


cap_leak.c compilation and changed the executable permissions to root and permissions to 4755.
Created the target fule "/etc/zzz"  with root and permission 0644  before executing the program.
<figure>
<img src=images/t9s1.png>
<figcaption><strong>Figure :</strong>Task 9 Step 1</figcaption>
</figure>
<figure>
<img src=images/t9s2.png>
<figcaption><strong>Figure :</strong>Task 9 Step 2</figcaption>
</figure>

<h3>Evidence</h3>


<figure>
<img src=images/t9s4.png>
<figcaption><strong>Figure :</strong>Task 9 Step 3</figcaption>
</figure>



On another terminal :
<figure>
<img src=images/t9s5.png>
<figcaption><strong>Figure :</strong>Task 9 Step 3 on another terminal</figcaption>
</figure>


<h3>Technical Explanation</h3>
<h4>Whats capacity leaking?</h4>
The open file descriptor returned by open("/etc/zzz", O_RDWR | O_APPEND), a process resource that encapsulates the kernel’s permission check and the open file state  is acquired when the process is running as root. That resource (the FD) remains valid and usable even after the process drops privileges via setuid(getuid()).


<h4>Kernel behavior that makes this possible</h4>

When the kernel performs an open() it checks the calling process’s credentials (UID/GID and capabilities) at open time and, if allowed, creates a file table entry and returns a file descriptor that references that open file table entry.


Subsequent I/O operations performed via that file descriptor do not re‑check filesystem permission bits against the process credentials; they operate on the already‑validated file reference (the kernel uses the open file handle which carries the access mode decided at open).


setuid() changes the UIDs of the process (real/effective/saved), but it does not automatically close open file descriptors. File descriptors are properties of the process, not of the UID; they persist across setuid() and execve() unless marked close‑on‑exec or explicitly closed.


execve() will replace the process image but will not automatically close FDs unless they have the FD_CLOEXEC flag set.


<h4>Why this allows writing after setuid(getuid())</h4>

The process opened /etc/zzz as root → the returned FD has write permission (because the check occurred while EUID=0).


After setuid(getuid()), the process runs as the non‑privileged user, but operations using the existing FD still use the privileges that were validated at open time (i.e., the kernel allows writes through that FD). Therefore the non‑privileged process can write to /etc/zzz by writing to that FD.


<h4>Why the performed steps are sufficient for the exploit to succeed</h4>
open("/etc/zzz", O_RDWR | O_APPEND) performed while the process EUID was root makes an FD with write access is returned.


setuid(getuid()) reduces the process UID but does not close or invalidate existing file descriptors.


execve("/bin/sh", ...) spawns a shell that inherits the open file descriptors (because FD_CLOEXEC was not set). The shell runs as the non‑privileged user but holds the FD.


Using shell redirection to that FD writes through the already‑opened FD and appends data to /etc/zzz.
Because the kernel granted the write access at open time, later writes through that FD succeed even though the process' UID is non‑privileged.

<h2>Mitigation</h2>
Open files only after dropping privileges


If the program does not need to access privileged files after dropping to user privileges, delay opening privileged files until after the appropriate privileges are obtained again (if ever) or avoid opening them while root.


Close privileged file descriptors before dropping privileges.


Explicitly call close(fd) for any descriptor that was opened while privileged and that the unprivileged context should not keep.


Use close‑on‑exec / FD_CLOEXEC .


Set fcntl(fd, F_SETFD, FD_CLOEXEC) when opening FDs that should not survive an execve(). This prevents FDs from being inherited across execve() calls. Note: FD_CLOEXEC does not prevent use of the FD in the same process before execve(),so closing before setuid() is preferable.


Clear kernel capabilities explicitly


If the process obtains kernel capabilities while privileged, clear them before dropping privileges. Use libcap: cap_set_proc() to set an empty capability set, or use prctl(PR_SET_KEEPCAPS, 0) appropriately to avoid keeping capabilities across UID changes.


Avoid using setuid binaries when possible


Use less risky privilege‑separation designs: run a small privileged daemon (carefully written) that performs the minimal privileged operations on behalf of unprivileged clients; use IPC and strict interfaces.


Least privilege and minimal window of privilege


Keep the code that runs with elevated privileges as small and simple as possible; drop privileges as early as possible and ensure no privileged resources remain.


Sanitize inherited resources at privilege drop


After calling setuid(), verify that no sensitive handles, sockets, or file descriptors remain that could grant elevated access.





   