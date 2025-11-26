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
<img >
<figcaption><strong>Figure 5:</strong> </figcaption>
</figure>


<figure>
<img >
<figcaption><strong>Figure 6:</strong> </figcaption>
</figure>
