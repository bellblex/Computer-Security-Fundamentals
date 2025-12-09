<h1>Secret-Key Encryption Lab</h1>
<h1>Task 1: Frequency Analysis</h1>
We began with the ciphertext provided in ciphertext.txt and generated frequency statistics using the supplied freq.py script. The resulting 1-gram, 2-gram, and 3-gram frequencies allowed me to begin identifying high-frequency letters and patterns typical in English.<figure>
<img src= images/t9v1.png>
<figcaption><strong>Figure 1:</strong> Run freq.py</figcaption>
</figure>

<figure > 
First we guessed based on the 1-gram most commun letters in English: n > E, y > T, v > A, x > O. 
And the same for 2-gram and 3-gram: yt > TH, tn > HE, mu > IN, nh > ER. 
ytn > THE,
vup > AND, ytv > THA, mxu > ION.
We then manually searched the ciphertext for very frequent short words that appear often in English, for exemple:
HAq > HAS, HAfE > HAVE, Ib > IF, Iq > IS. 

<img src= images/t9v2.png>
<figcaption><strong>Figure 2:</strong> tr command to progressively replace discovered mappings  </figcaption>
</figure>
As more plaintext letters were identified, more easy were to see new ones.
For example: SUNDAd matched SUNDAY, OSaARS matched OSCARS
, AgOUT matched ABOUT, RIrHT matched RIGHT.

<figure>
<img src= images/t9v3.png>
<figcaption><strong>Figure 3:</strong> Complete final substitution key </figcaption>
</figure>

<h1> Task 2: Encryption using Different Ciphers and Modes</h1>

<figure>
<img src = images/t9v4.png>
<figcaption><strong>Figure 4: file plaintext.txt with more than 1000 bytes</strong> </figcaption>
</figure>

<h5>Encrypting plaintext.txt with diferent modes:</h5>
<figure>
<img src="images/t9v5.png">
<figcaption><strong>Figure 5: Encryption using aes-128-ecb</strong></figcaption>
</figure>

<figure>
<img src="images/t9v6.png">
<figcaption><strong>Figure 6: Encryption using aes-128-cbc</strong></figcaption>
</figure>

<figure>
<img src="images/t9v7.png">
<figcaption><strong>Figure 7: Encryption using aes-128-ctr</strong></figcaption>
</figure>
<br>

<h5>Decrypting the Ciphertexts</h5>

<figure>
<img src= images/t9v8.png>
<figcaption><strong>Figure 8: Decryption of aes-128-ecb ciphertext</strong></figcaption>
</figure>

<figure>
<img src= images/t9v9.png>
<figcaption><strong>Figure 9: Decryption of aes-128-cbc ciphertext</strong></figcaption>
</figure>

<figure>
<img src= images/t9v10.png>
<figcaption><strong>Figure 10: Decryption of aes-128-ctr ciphertext</strong></figcaption>
</figure>

<h3>Flags Explanation</h3>

<h4>Encryption</h4>
<p><strong>Common to all modes:</strong></p>
<ul>
  <li><code>-e</code> → encrypt</li>
  <li><code>-in</code> → input file</li>
  <li><code>-out</code> → output ciphertext file</li>
  <li><code>-K</code> → encryption key in hexadecimal form</li>
  <li><code>-aes-128-*</code> → AES algorithm with specific block mode</li>
</ul>

<p><strong>Mode-specific:</strong></p>
<ul>
  <li><strong>ECB:</strong> does not require <code>-iv</code></li>
  <li><strong>CBC:</strong> requires <code>-iv</code></li>
  <li><strong>CTR:</strong> requires <code>-iv</code></li>
</ul>

<h4>Decryption</h4>
<p>The same flags are used, except:</p>
<ul>
  <li><code>-e</code> is replaced by <code>-d</code> to decrypt</li>
</ul>

<h3>Differences Between the Modes</h3>

<h4>AES-128-ECB</h4>
<ul>
  <li>Encrypts each block independently</li>
  <li>Does not use an IV</li>
  <li>Patterns in the plaintext remain visible in the ciphertext</li>
  <li>Considered insecure for almost all practical purposes</li>
</ul>

<h4>AES-128-CBC</h4>
<ul>
  <li>Each plaintext block is XORed with the previous ciphertext block</li>
  <li>The first block uses the IV</li>
  <li>Padding is required to complete the final block</li>
  <li>Errors propagate: corruption in one ciphertext block affects the next plaintext block</li>
  <li>More secure than ECB</li>
</ul>

<h4>AES-128-CTR</h4>
<ul>
  <li>Turns AES into a stream cipher using a counter</li>
  <li>No padding required</li>
  <li>Each byte of plaintext is XORed with a keystream byte</li>
  <li>Encryption and decryption perform the same operation (XOR)</li>
</ul>

<h3>Main Difference Between AES-128-CTR and the Block Modes (ECB/CBC)</h3>
<p>
The fundamental difference is that AES-128-CTR operates as a stream cipher, while ECB and CBC are block cipher modes.  
CTR mode does not use padding, does not chain blocks, and applies XOR with a keystream, making encryption and decryption symmetric.  
In contrast, ECB and CBC operate on 16-byte blocks, require padding, and exhibit error propagation between blocks (in the case of CBC).
</p>

<h1>Task 5: Error Propagation – Corrupted Cipher Text</h1>


<h3>Preparation</h3>

<p>
The file plaintext.txt (≥ 1000 bytes), previously created in Task 2, was used for this purpose.
As well as the encrypted aes-128 files created in task2.
</p>



<h3>Ciphertext Corruption</h3>

<p>
The instructions required modifying the byte at position 50 × G (G is the group number).
In this case, Offset = 50 × 9 = 450 (decimal) = 0x1C2 (hex).
</p>


<p>
In each cipher_*.bin file, the byte at offset 450 was replaced with 0x11 using the bless hex editor.
</p>

<h3>Decryption of Corrupted Ciphertexts</h3>

<figure>
<img src= images/t9v11.png>
<figcaption><strong>Figure 11: Decryption of aes-128 ciphertexts</strong></figcaption>
</figure>

<h3>Comparison with the Original Plaintext</h3>

<p>Visual comparison:</p>

<figure>
<img src= images/t9v12.png>
<figcaption><strong>Figure 12: using diff</strong></figcaption>
</figure>

<p>Counting the number of differing bytes:</p>

<figure>
<img src= images/t9v13.png>
<figcaption><strong>Figure 13: lost bytes</strong></figcaption>
</figure>

<h3>Results Per Mode</h3>

<h4> AES-128-ECB</h4>

<p>
ECB encrypts each block independently.  
Corrupting one byte of ciphertext corrupts exactly one full block during decryption (16 bytes).
</p>

<p><strong>Affected block:</strong> 0x1C0–0x1CF</p>

<p><strong>Bytes lost:</strong> 16 </p>


<h4>AES-128-CBC</h4>

<p>
In CBC decryption:
</p>

<ul>
  <li>The corrupted ciphertext block decrypts entirely into garbage (16 bytes).</li>
  <li>One byte of the next block becomes corrupted (due to XOR with the corrupted byte).</li>
</ul>

<p><strong>Affected block:</strong> 0x1C0–0x1CF and 0x1D2</p>

<p><strong>Total bytes lost:</strong> 17</p>


<h4>AES-128-CTR</h4>

<p>
CTR mode behaves as a stream cipher.  
Each byte of ciphertext corresponds to one byte of plaintext independently.
Thus, corrupting one ciphertext byte affects only one plaintext byte.
</p>

<p><strong>Affected block:</strong> 0x1C2</p>

<p><strong>Total bytes lost:</strong> 1</p>

<h1>Challenge</h1>

<p>Since we had the hint “Fundamentos de Segurança Informática” and knew that the encrypted message was intended to answer the question: 
“O que deve acontecer aos gatos gordos?”, we used this contextual information to narrow down possible keys.</p>

<p>To automate the process, we created a Python script to test multiple candidate keys and observe the outputs for each. The script loops through each character in the ciphertext, selecting the corresponding key character while cycling through the key. It then computes the shift based on the key character to produce the decrypted message.</p>

<figure>
    <img src="images/l9_d1.png" alt="Python script">
    <figcaption><strong>Figure 14:</strong> Python script</figcaption>
</figure>




<figure>
    <img src="images/l9_d2.png" alt="Output">
    <figcaption><strong>Figure 15:</strong>  Script's  output</figcaption>
</figure>
<p>The key "FSI25" produced the only message with a meaningful result:</p>

<blockquote>
INTERCHANGINGMINDCONTROLCOMELETTHEREVOLUTIONTAKEITSTOLLIFYOUCOULDFLICKASWITCHANDOPENYOUR3RDEYEYOUDSEETHATWESHOULDNEVERBEAFRAIDTODIERISEUPANDTAKETHEPOWERBACKITSTIMETHE
</blockquote>

<p>Although this was not a direct answer to the question, it contains part of the lyrics from Muse's Uprising , which includes the phrase “Fat cats should have a heart attack.” Therefore, the challenge was successfully concluded.</p>







