


<h2>Enviromment Setup</h2>

<figure>
<img src=1.png >
<figcaption><strong>Figure:</strong> Enviroment Setup</figcaption>
</figure>


<h2>Task 1: Getting Familiar with Shellcode</h2>

<figure>
<img src=2.png >
<figcaption><strong>Figure:</strong> Running 32 bitwith execstack</figcaption>
</figure>


<figure>
<img src=3.png >
<figcaption><strong>Figure:</strong> Enviroment Setup</figcaption>Running 32 bit without execstack
</figure>

<h3>Execution a32.out</h3>
This shows that when the a32.out is compiled without the -m32 flag the program fails with Segmentation false because the CPU doesn't run instructions with the area marked as non-executable(NX bit), however with the flag "-m32" the programm runs a shell code.

<h3>Execution a64.out</h3>
<figure>
<img src=5.png >
<figcaption><strong>Figure:</strong> Running 64 bit without execstack</figcaption>
</figure>

<figure>
<img src=6.png >
<figcaption><strong>Figure:</strong>Running 64 bit with execstack<figcaption>
</figure>


This means that "-z execstack" makes the stack executable in 32 bits and 64 bits,allowing to run shellcode.Whithout it the OS prevents the execution with segmentation fault.


<h2> Task 2: Understanding the Vulnerable Program</h2>
<figure>
<img src=7-1.png >
<figcaption><strong>Figure:</strong>Change L1 to 172<figcaption>
</figure>

Here we changed the L1 variable to 172(100+8*9).

<figure>
<img src=8.png >
<figcaption><strong>Figure:</strong>Make stack-l1 Output<figcaption>
</figure>
Then we compiled using make.

<h3> Task 3: Launching Attack on 32-bit Program</h3>


<figure>
<img src=9.png>
<figcaption><strong>Figure:</strong> Running stack-l1-dbg<figcaption>
</figure>



First we criated the badfile,then ran "gdb ./stack-L1-dbg".Then we created a a breakpoint on the vulnerable function "bof" with "b bof".
<figure>
<img src=10.png>
<figcaption><strong>Figure:</strong> Executing "run"<figcaption>
</figure>
After that , we executed "run".

<figure>
<img src=11.png>
<figcaption><strong>Figure:</strong> Executing "next"  <figcaption>
</figure>

Then we got executed "next",displaying strcpy(buffer, str) .

<figure>
<img src=12.png>
<figcaption><strong>Figure:</strong> getting ebp,buffer's address and offset values <figcaption>
</figure>
We then obtained the ebp,buffer's address and offset values.

<figure>
<img src=13.png>
<figcaption><strong>Figure:</strong> Changing exploit.py<figcaption>
</figure>

With the information from before, we adusted the exploit.py: Added the 32-bit shellcode from "call_shellcode.c",changed the start variable to 400 (arbitrary),the offset to 180 (calculated before) and lastly the ret variable to 0xffffc8d4+400

<figure>
<img src=14.png>
<figcaption><strong>Figure:</strong> Running exploit<figcaption>
</figure>

This means that we have root privilege.