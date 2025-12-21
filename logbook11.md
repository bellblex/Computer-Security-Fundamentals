<h1>Public-Key Infrastructure (PKI) Lab</h1>
<h2>Environment setup</h2>

We downloaded the files from <code>category-crypto/Crypto_PKI</code> then ran the containers.
<br>We also added to the "/etc/hosts":
<br><code>10.9.0.80 www.bank32.com<br>
10.9.0.80 www.tiago2025.com</code>


<h2>Task 1: Becoming a Certificate Authority (CA)</h2>
We first created the serial, index.txt and the necessary folders .Then we copied the openssl.conf to our working folder.Finally we uncommented the "unique_subject" line on that conf file to allow the creation of self-sign certificates:
<figure>
<img src= images/logbook11/image.png>
<figcaption><strong>Figure 1:</strong> File creation</figcaption>
</figure>




We then ran the command <code>openssl req -x509 -newkey rsa:4096 -sha256 -days 3650 \
-keyout ca.key -out ca.crt
</code> in order to create a private and public keys, and a self-sign certificate.


We choose the password "fsi25" with the following information:
<br><code>
Country Name (2 letter code) [AU]:PT<br>
State or Province Name (full name) [Some-State]:Porto<br>
Locality Name (eg, city) []:Porto<br>
Organization Name (eg, company) [Internet <br>Widgits Pty Ltd]:FEUP<br>
Organizational Unit Name (eg, section) []:LEIC
Common Name (e.g. server FQDN or YOUR name) []:Tiago<br>
Email Address []:up202304762@up.pt</code>

As we can see here:
<figure>
<img src= images/logbook11/image-1.png>
<figcaption><strong>Figure 2:</strong> Self Certificate and Key creation</figcaption>
</figure>


We then ran the command <code>openssl x509 -in ca.crt -text -noout
</code> ,which displays the decoded content in the "ca.crt" file.

<figure>
<img src= images/logbook11/image-2.png>
<figcaption><strong>Figure 3:</strong> ca.crt content</figcaption>
</figure>


Then we ran the command   <code>openssl rsa -in ca.key -text -noout
</code>, which displays the CA's private key.
<figure>
<img src= images/logbook11/image-3.png>
<figcaption><strong>Figure 4:</strong> CA private key I</figcaption>
</figure>
<figure>
<img src= images/logbook11/image-4.png>
<figcaption><strong>Figure 5:</strong> CA private key II</figcaption>
</figure>



<h3>What part of the certificate indicates this is a CA’s certificate?</h3>
Here:
<figure>
<img src= images/logbook11/image-5.png>
<figcaption><strong>Figure 6:</strong> Task 1 Sub task 1</figcaption>
</figure>

This means that the certificate belongs to a Certificate Authority.
<h3> What part of the certificate indicates this is a self-signed certificate?</h3>
<figure>
<img src= images/logbook11/image-6.png>
<figcaption><strong>Figure 7:</strong> Task 1 Sub task 2</figcaption>
</figure>
<figure>
<img src= images/logbook11/image-7.png>
<figcaption><strong>Figure 8:</strong> Task 1 Sub task 3</figcaption>
</figure>

This shows that the issuer and the subject are  the same and that the X509v3 Subject Key Identifier and e X509v3 Authority Key Identifier are the same therefore the certicate is self-assigned .

<h3>In the RSA algorithm, we have a public exponent e, a private exponent d, a modulus n, and two secret
numbers p and q, such that n = pq. Please identify the values for these elements in your certificate
and key files.</h3>

|Field|ca.key|ca.crt|
|---|---|---|
|Public exponent e|publicExponent|exponent|
|Private exponent d|privateExponent||
|Modulus |  modulus|modulus|
|Secret number p| prime1||
|Secret number q| prime2||

The values for this values can be found on the previous images .
<h2> Task 2: Generating a Certificate Request for Your Web Server</h2>


We wrote the following comando to generate a CSR for www.tiago2025.com

<code>openssl req -newkey rsa:2048 -sha256 \
    -keyout server.key -out server.csr \
    -subj "/CN=www.tiago2025.com/O=Tiago 2025 Inc./C=US" \
    -passout pass:dees
</code>,which created a "server.key" and a "server.csr". The "server.csr" is a Certificate Signing Request that contains the identity and the public key an the "server.key" contains the private key.


The command outputed this :

<figure>
<img src= images/logbook11/image-8.png>
<figcaption><strong>Figure 9:</strong> CSR creation</figcaption>
</figure>


Then we ran a similar code to add two alternative names.

<code>openssl req -newkey rsa:2048 -sha256 \
    -keyout server.key -out server.csr \
    -subj "/CN=www.tiago2025.com/O=tiago2025 Inc./C=US" \
    -passout pass:dees \
    -addext "subjectAltName = DNS:www.tiago2025.com,DNS:www.tiago2024A.com,DNS:www.tiago2025B.com"
</code>



which outputed:
<figure>
<img src= images/logbook11/image-9.png>
<figcaption><strong>Figure 10:</strong> Adding aliases</figcaption>
</figure>



We can run the command 
<code>openssl req -in server.csr -text -noout
</code>
to if the the extensions were successfully created:

<figure>
<img src= images/logbook11/image-10.png>
<figcaption><strong>Figure 11:</strong> Extension verification</figcaption>
</figure>



<h2> Task 3: Generating a Certificate for your server</h2>
We first uncomment the "copy_extensions" line in the "openssl.cnf".<br>


We ran the command<code>openssl ca -config openssl.cnf -policy policy_anything \
-md sha256 -days 3650 \
-in server.csr -out server.crt -batch \
-cert ca.crt -keyfile ca.key</code> to generate the certificate for "www.tiago2025.com"

outputing this :
<figure>
<img src= images/logbook11/image-11.png>
<figcaption><strong>Figure 12:</strong> tiago2025.com certificate</figcaption>
</figure>



<h2>Task 4: Deploying Certificate in an Apache-Based HTTPS Website</h2>
On the container terminal we created a file "tiago2025.conf" on the folder "/etc/apache2/sites-available" with the following content
<figure>
<img src= images/logbook11/image-12.png>
<figcaption><strong>Figure 13:</strong> tiago2025.conf</figcaption>
</figure>

Outside of the container's terminal we ran the following comand to copy the "server.key" and "server.crt" to the container "certs" folder.<br>
<code>docker cp server.key 0e118f826176:/certs/tiago.key &&
docker cp server.crt 0e118f826176:/certs/tiago.crt
</code>

On the container's terminal we ran :<br>
<code>a2enmod ssl           
a2ensite tiago2025    
service apache2 start</code>

<figure>
<img src= images/logbook11/image-13.png>
<figcaption><strong>Figure 14:</strong> Server setup</figcaption>
</figure>

Now when we enter the "www.tiago2025.com":
<figure>
<img src= images/logbook11/image-14.png>
<figcaption><strong>Figure 15:</strong> tiago2025.com showcase</figcaption>
</figure>

This shows that everything is working,
however it also shows that the site it's not secure, as indicated by the lock with the red symbol. this happens because our CA isn't recognized by the browser.

To fix this issue we just added our "ca.crt" to the browser's certificates
<figure>
<img src= images/logbook11/image-15.png>
<figcaption><strong>Figure 16:</strong> Adding our ca.crt I</figcaption>
</figure>

We selected the import option and chose the ca.crt
<figure>
<img src= images/logbook11/image-16.png>
<figcaption><strong>Figure 17:</strong> Adding our ca.crt II</figcaption>
</figure>

We can see that it was added here:
<figure>
<img src= images/logbook11/image-17.png>
<figcaption><strong>Figure 18:</strong> Adding our ca.crt III</figcaption>
</figure>

Now if we go to "https://tiago2025.com" we can the the green index.WHich means that the browser recognizes the certificate.
<figure>
<img src= images/logbook11/image-18.png>
<figcaption><strong>Figure 19:</strong>tiago2025 with https </figcaption>
</figure>

<h2> Task 5: Launching a Man-In-The-Middle Attack</h2>

For this task we wanted to use "www.gitlab.com" so we created a "gitlab.conf"  file 
<figure>
<img src= images/logbook11/image-20.png>
<figcaption><strong>Figure 20:</strong> gitlab.conf creation</figcaption>
</figure>
And added  "10.9.0.80 www.gitlab.com" to our "/etc/hosts".
Then we ran the following on the container's terminal:<br>
<code>a2enmod ssl        <br>     
a2ensite gitlab          <br>
service apache2 restart</code>

Now to see if it worked we simply went to  https://www.gitlab.com
<figure>
<img src= images/logbook11/image-21.png>
<figcaption><strong>Figure 21:</strong> gitlab.com insecure</figcaption>
</figure>

The displayed security warning happens because our certificate is self‑signed and not issued by a trusted Certificate Authority. Even with the redirection from the  "www.gitlab.com" to our server, the browser still validates the server’s certificate. Since the certificate cannot be verified a, the browser detects a potential Man‑in‑the‑Middle attack.


<h2>Task 6: Launching a Man-In-The-Middle Attack with a Compromised CA</h2>

We replicated the steps for "tiago2025.com" for "gitlab.com" with the following commands.<br>

<code>openssl req -newkey rsa:2048 -sha256 \
-keyout gitlab.key -out gitlab.csr \
-subj "/CN=www.gitlab.com/O=GitLab Inc./C=US" \
-addext "subjectAltName = DNS:www.gitlab.com"
</code><br>
Then:<br>
<code>openssl ca -config openssl.cnf \
-policy policy_anything \
-md sha256 -days 365 \
-in gitlab.csr -out gitlab.crt -batch \
-cert ca.crt -keyfile ca.key
</code>
<br>
Finally we copied the "gitlab.key" and "gitlab.crt" to the container's cert folder.<br>
<code>docker cp gitlab.key 0e118f826176:/certs/gitlab.key &&
docker cp gitlab.crt 0e118f826176:/certs/gitlab.crt
</code>
<figure>
<img src= images/logbook11/image-22.png>
<figcaption><strong>Figure 22:</strong> gitlab key and crt creation</figcaption>
</figure>
We  changed our "gitlab.conf" and add "10.9.0.80 about.gitlab.com" to our "/etc/hosts", because the site redirects to "abou.gitlab.com" automatically.
<figure>
<img src= images/logbook11/image-27.png>
<figcaption><strong>Figure 23:</strong> gitlab.conf changes</figcaption>
</figure>

Finally we just ran on the docker's terminal<br> <code>a2ensite gitlab
service apache2 restart</code>
<figure>
<img src= images/logbook11/image-23.png>
<figcaption><strong>Figure 24:</strong> server setup</figcaption>
</figure>



Then we visited "gitlab.com".




<figure>
<img src= images/logbook11/image-26.png>
<figcaption><strong>Figure 25:</strong> gitlab with our certificate</figcaption>
</figure>

Our attack succeeds because we possess the private key of a trusted root Certificate Authority. With  this key, we are able to generate valid certificates for arbitrary domains, such as www.gitlab.com.

This experiment demonstrates that if a trusted root CA is compromised, an attacker can issue certificates for any HTTPS website and carry out man-in-the-middle attacks that are effectively undetectable by end users. Because web browsers rely entirely on trusted CAs to validate TLS certificates, the compromise of a root CA completely undermines the security guarantees provided by HTTPS.

This shows why protecting CA private keys it's crucial. From a defensive perspective,we could revoke the compromised CA, thereby rendering all certificates issued by it untrusted. A new CA and key pair must then be generated and redistributed.