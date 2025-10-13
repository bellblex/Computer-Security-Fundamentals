**Task 1: Manipulating Environment Variables**

Objective: Use Bash to view, create, export and remove environment variables.
Commands:
- printenv or env — list all environment variables.
- printenv PWD or env | grep PWD — show a specific variable’s value.
- export NAME=value — set and export a variable so child processes inherit it.
- unset NAME — remove a variable from the current shell environment.

**Task 2: Passing Environment Variables from Parent Process to Child Process**

Objective:
To observe whether a child process created with fork() inherits the environment variables of its parent process.

Step 1:
Compiling and ran the given program myprintenv.c. Only the child process printed its environment variables.
 
Step 2: Commented out the printenv() in the child section and uncommented it in the parent section. Then recompiled and ran. Now, only the parent process printed its environment variables.

Step 3: Comparing both outputs:
diff file1 file2 - Result: No difference between the two files.

Conclusion:
The environment variables of the parent process are inherited by the child process created using fork(). This shows that the child process starts with a duplicate copy of the parent’s environment table, confirming that environment variables are part of the inherited process state.

**Task 3: Environment Variables and execve()**

Objective:
To understand how environment variables behave when a new program is executed using the execve() system call, and to observe whether they are inherited by the new program.

Step 1:
Compiled and ran the provided program myenv.c. The program executed, but since the execve() call used a NULL environment. No environment variables were displayed.

Step 2:
Modified the line to execve("/usr/bin/env", argv, environ);
This time, the /usr/bin/env command printed all the environment variables, just like when running env directly from the shell.

Conclusion:
The new program executed by execve() does not automatically inherit the parent’s environment variables unless they are explicitly passed as the third argument.
If NULL is provided, the new process starts with an empty environment; if the parent’s environ is passed, the environment variables are inherited.

**Task 4: Environment Variables and system()**

Objective:
To examine how environment variables are handled when executing a new program using the system() function.

Observation:
The output displayed the full list of environment variables, the same as when running the env command directly from the shell.
This shows that system() inherits and passes the caller’s environment to the new process.

Explanation:
The system() function internally runs: /bin/sh -c "command" and uses execl() (which eventually calls execve()), passing the current environment array (environ) to /bin/sh.
Therefore, the environment variables of the calling process are automatically inherited by the shell and by any command it executes.

Conclusion:
Programs executed through system() inherit the environment variables of the calling process, because system() launches a new shell (/bin/sh) with the parent’s environment already passed to it.

**Task 5: Environment Variable and Set-UID Programs**