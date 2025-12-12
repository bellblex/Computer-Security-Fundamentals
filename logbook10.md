<h1>Enviroment Setup</h1>
Firstly we downloaded the labsetup and ran the containers. 
We then provided url to see if everything was working
<br><code>http://www.seedlab-hashlen.com/?myname=JohnDoe&uid=1001&lstcmd=1
&mac=dc8788905dbcbceffcdd5578887717c12691b3cf1dac6b2f2bcfabc14a6a7f11
</code>

<figure>
<img src= images/logbook10/Setup.png>
<figcaption><strong>Figure 1:</strong> Enviroment Setup</figcaption>
</figure>


<h1> Task 1: Send Request to List Files</h1>


In order to perform this task sucessfully we needed to complete the following template:
<br><code>http://www.seedlab-hashlen.com/?myname=<name>&uid=<need-to-fill>
&lstcmd=1&mac=<need-to-calculate></code>

For the name we chose "Tiago Oliveira" and the 1003 for the UID. 
Then in order to calculate the MAC we used this simple comand:

<code> echo -n "793zye:myname=TiagoOliveira&uid=1003&lstcmd=1" | sha256sum</code>


We then obtained the MAC address.
<figure>
<img src= images/logbook10/t1_1.png>
<figcaption><strong>Figure 2:</strong> MAC Address Computation</figcaption>
</figure>


Now that we had all the necessary information we completed the template:
<code>http://www.seedlab-hashlen.com/?myname=TiagoOliveira&uid=1003
&lstcmd=1&mac=3903df02c25ba22a55423518af689b7bb58c502c70337e301da60005ebc2e9c6</code>

We then pasted the URL in the browser
<figure>
<img src= images/logbook10/t1_2.png>
<figcaption><strong>Figure 3:</strong> URL Demonstration</figcaption>
</figure>
This shows that the URL was correctly computated.



<h2>Task</h2>
In order to send a donwload request to the server we simply will follow the Lab example: <br><code>http://www.seedlab-hashlen.com/?myname=JohnDoe&uid=1001&lstcmd=1
&download=secret.txt
&mac=dc8788905dbcbceffcdd5578887717c12691b3cf1dac6b2f2bcfabc14a6a7f11</code>
However we replaced the name and UID for TiagoOliveira and 1003. and calculate the respective MAC.


<figure>
<img src= images/logbook10/t1_3.png>
<figcaption><strong>Figure 4:</strong> Download Mac Computation</figcaption>
</figure>


Then we computed the full url.
<code>http://www.seedlab-hashlen.com/?myname=TiagoOliveira&uid=1003&lstcmd=1
&download=secret.txt
&mac=95cd151a4753bde69f9c7f4e07f741c4d7739c79e1890ac2d4a78c06bd3afdd7</code>


Finally we tested it.
<figure>
<img src= images/logbook10/t1_4.png>
<figcaption><strong>Figure 5:</strong> Download URL Demonstration</figcaption>
</figure>
This shows that the computation was correct.


<h2>Moodle Task</h2>
In order to experiment with the url we decided to see how the server reacts to wrong urls.We used the previous url as a base.First we tried to change the UID to 1001.
<figure>
<img src= images/logbook10/t1_5.png>
<figcaption><strong>Figure 6:</strong> Wrong UID</figcaption>
</figure>

We then changed the name to "Tiago".
<figure>
<img src= images/logbook10/t1_6.png>
<figcaption><strong>Figure 7:</strong> Wrong Name</figcaption>
</figure>


Then we removed the &mac=...
<figure>
<img src= images/logbook10/t1_7.png>
<figcaption><strong>Figure 8:</strong> No MAC</figcaption>
</figure>
Lastly we changed just the last element of the MAC address to 'e'.
<figure>
<img src= images/logbook10/t1_8.png>
<figcaption><strong>Figure 9:</strong> One character Change</figcaption>
</figure>

This shows that in order for the server to accept the URL. It must have the correct name, UID, and MAC addresses.

<h1> Task 2: Create Padding</h1>

Our message M ="793zye:myname=TiagoOliveira&uid=1003&lstcmd=1". It has a length of 45.Therefore the padding is 64-45=19 bytes including the 8 bytes for the length field.SHA256 uses 1 byte "\x80", 8 bytes for the length field in Big endian and the rest is "\x00".Therefore our length field will be: <code>"\x00\x00\x00\x00\x00\x00\x01\x68"</code>

So SHA256 was performed on the following message:

<br>"793zye:myname=TiagoOliveira&uid=1003&lstcmd=1"
<br>"\x80"
<br>"\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00"
<br>"\x00\x00\x00\x00\x00\x00\x01\x68"

All the hexadecimal numbers in the padding need to be encoded by changing \x to % :
<code>793zye:myname=TiagoOliveira&uid=1003&lstcmd=1%80%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%00%01%68</code>


<h1> Task 3: The Length Extension Attack</h1>

Now we calculated the MAC for our message M:

<figure>
<img src= images/logbook10/t3_9.png>
<figcaption><strong>Figure 10:</strong>MAC Calculation</figcaption>
</figure>


Then we changed the "length_ext.c" to fit our needs as following:


<figure>
<img src= images/logbook10/code_leng.png>
<figcaption><strong>Figure 10:</strong>Length_ext.c</figcaption>
</figure>
Then we compiled and ran the code  :

<figure>
<img src= images/logbook10/code_compiling.png>
<figcaption><strong>Figure 11:</strong>Code output</figcaption>
</figure>
Now , we just added the output to our padded message  and pasted the resulting url on the browser. 


<figure>
<img src= images/logbook10/final_t3.png>
<figcaption><strong>Figure 12:</strong>Task 3 Sucess</figcaption>
</figure>

This demonstrates that both Task 2 and Task 3 were successfully completed. The success follows from the fact that SHA-256 is vulnerable to length extension attacks: once the MAC of the original message M is known, the internal hash state after processing that message can be reused as the initial state for  additional hashing . This is what the length_ext.c  implements. By assigning c.h[i] to the values extracted from the known MAC, we can resume hashing from the server’s internal state without needing to know the secret key.

It is also essential that the original message plus its padding occupy exactly 64 bytes. Because the secret key length is fixed but unknown, we simulate the processing of the first block by invoking SHA256_Update 64 times with a  filler byte. This advances the message length counter to the correct position, making the hashing state identical to the server’s state after it processes the legitimate message.

