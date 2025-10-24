<h1>Buffer Overflow Attack Lab</h1>
<h2>Enviromment Setup</h2>

<figure>
<img src=images/1.png>
<figcaption><strong>Figure 1:</strong> Environment Setup</figcaption>
</figure>

<h2>Question 1</h2>
<h3>Task 1: Getting Familiar with Shellcode</h3>

<figure>
<img src=images/2.png >
<figcaption><strong>Figure 2:</strong> Running 32 bitwith execstack</figcaption>
</figure>


<figure>
<img src=images/3.png >
<figcaption><strong>Figure 3:</strong> Environment Setup</figcaption>Running 32 bit without execstack
</figure>

<h4>Execution a32.out</h4>
This shows that when the a32.out is compiled without the -m32 flag the program fails with Segmentation false because the CPU doesn't run instructions with the area marked as non-executable(NX bit), however with the flag "-m32" the programm runs a shell code.

<h4>Execution a64.out</h4>
<figure>
<img src=images/5.png >
<figcaption><strong>Figure 4:</strong> Running 64 bit without execstack</figcaption>
</figure>

<figure>
<img src=images/6.png >
<figcaption><strong>Figure 5:</strong> Running 64 bit with execstack<figcaption>
</figure>


This means that "-z execstack" makes the stack executable in 32 bits and 64 bits,allowing to run shellcode. Without it the OS prevents the execution with segmentation fault.


<h3> Task 2: Understanding the Vulnerable Program</h3>
<figure>
<img src=images/7-1.png >
<figcaption><strong>Figure 6:</strong> Change L1 to 172<figcaption>
</figure>

Here we changed the L1 variable to 172(100+8*9).

<figure>
<img src=images/8.png >
<figcaption><strong>Figure 7:</strong> Make stack-l1 Output<figcaption>
</figure>
Then we compiled using make.

<h3> Task 3: Launching Attack on 32-bit Program</h3>


<figure>
<img src=images/9.png>
<figcaption><strong>Figure 8:</strong> Running stack-l1-dbg<figcaption>
</figure>



First we created the badfile, then ran "gdb ./stack-L1-dbg". Then we created a a breakpoint on the vulnerable function "bof" with "b bof".

<figure>
<img src=images/run1.png>
<img src=images/run2.png>
<figcaption><strong>Figures 9 & 10:</strong> Executing "run"<figcaption>
</figure>
After that, we executed "run".

<figure>
<img src=images/next1.png>
<img src=images/next2.png>
<figcaption><strong>Figure 11 & 12:</strong> Executing "next"<figcaption>
</figure>

Then we got executed "next", displaying strcpy(buffer, str).

<figure>
<img src=images/ebp.png>
<figcaption><strong>Figure 13:</strong> Getting ebp,buffer's address and offset values <figcaption>
</figure>
We then obtained the ebp, buffer's address and offset values.

<figure>
<img src=images/exploit.png>
<figcaption><strong>Figure 14:</strong> Changing exploit.py<figcaption>
</figure>

With the information from before, we adjusted the exploit.py: Added the 32-bit shellcode from "call_shellcode.c", changed the start variable to 200 (arbitrary), the offset to 180 (where 180 is the distance from &buffer to EBP and + 4 points to the saved return address) and lastly the ret variable to 0xffffcab4+ 200

<figure>
<img src=images/runexploit.png>
<figcaption><strong>Figure 15:</strong> Running exploit<figcaption>
</figure>

The exploit was successful because we obtained a Shell with root acess. Based on the values obtained in GDB, we built a 517-byte payload containing a NOP sled and a 32-bit shellcode. Then when we ran "./stack-L1 < badfile", we obtained a shell with root access.The attack's success is due to correct offset, the stack being marked executable and ret pointing into the NOP sled. 

<h2>Question 2</h2>


After creating a badfile that successfully triggers the overflow, we used GDB to inspect the stack region where the overflow occurred.  
The objective was to identify the exact locations where the shellcode begins and where the saved return address was overwritten, confirming that it points to the shellcode.

<h3>Getting the buffer and frame pointer addresses</h3>

<figure>
  <img src="images/1a.png">
  <figcaption><strong>Figure 18:</strong> Getting Addresses & Inspecting the overflowed memory region</figcaption>
</figure>

We printed the address of &buffer and $ebp to calculate the offset between them.

The GDB output shows a difference of 180 bytes between &buffer and EBP. Since the saved return address is stored 4 bytes after the saved EBP, the saved return address location is &buffer + 180 + 4 (i.e. at the saved-return slot).

Next, we examined the contents of the buffer region using:
<pre>(gdb) x/128xb &buffer</pre>
We observed a long sequence of 0x90 bytes, which correspond to <strong>NOP instructions</strong> (the NOP-sled).


<h3>Checking the saved return address</h3>

<figure>
  <img src="images/a2.png">
  <figcaption><strong>Figure 19: Inspected the word stored at $ebp + 4. </strong> </figcaption>
</figure>


We then inspected the word stored at <code>$ebp + 4</code> (the saved return address):

<pre>(gdb) x/1xw $ebp+4
0xffffcb6c: 0xffffcb7c
</pre>

This shows that the return address has been overwritten with <code>0xffffcb7c</code>.

Next, we printed the computed address of the shellcode inside the buffer to confirm that it matches the overwritten return address:

<pre>(gdb) p/x (void *)((char*)$1 + 200)
$5 = 0xffffcb7c
</pre>

Both commands show the same address (<code>0xffffcb7c</code>), confirming that the saved return address now points directly to the start of the shellcode.

<h3>Locating the shellcode</h3>
<figure>
  <img src="images/a3.png">
  <figcaption><strong>Figure 20: </strong>  Verified shellcode starting at offset start presence.</figcaption>
</figure>

We placed the shellcode starting at offset start = 200 in the payload and verified its presence using:
<pre>(gdb) x/32xb (void *)((char*)$1 + 200)</pre>
The output showed the expected 32-bit shellcode.



<h3>Summary</h3>

<table>
  <tr><th>Item</th><th>Value</th></tr>
  <tr><td>&buffer</td><td>0xffffcab4</td></tr>
  <tr><td>EBP</td><td>0xffffcb68</td></tr>
  <tr><td>Offset (EBP - &buffer)</td><td>180 bytes</td></tr>
  <tr><td>Saved return address ($ebp + 4)</td><td>0xffffcb7c</td></tr>
  <tr><td>Shellcode start (offset 200)</td><td>0xffffcb7c</td></tr>
</table>

<h3>Conclusion</h3>

The GDB inspection confirmed that:
<ul>
  <li>The overflow correctly overwrote the saved return address.</li>
  <li>The new return address (0xffffcb7c) points directly to the NOP-sled and shellcode region.</li>
</ul>

When bof returns, execution jumps to this address and executes the injected shellcode, successfully demonstrating a working buffer-overflow exploit.
