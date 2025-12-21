<h1>Public-Key Infrastructure (PKI) Lab</h1>
<h2>Environment setup</h2>

We downloaded the files from <code>category-crypto/Crypto_PKI</code> then ran the containers.
<br>We also added to the "/etc/hosts":
<br><code>10.9.0.80 www.bank32.com
10.9.0.80 www.tiago2025.com</code>


<h2>Task 1: Becoming a Certificate Authority (CA)</h2>
We first created the necessary folders and the files index.txt and serial.We also uncomment the "unique_subject" line.:

![alt text](image.png)


We then ran the command <code>openssl req -x509 -newkey rsa:4096 -sha256 -days 3650 \
-keyout ca.key -out ca.crt
</code>

we choose the password "fsi25" with the information:
<br>"
Country Name (2 letter code) [AU]:PT
State or Province Name (full name) [Some-State]:Porto
Locality Name (eg, city) []:Porto
Organization Name (eg, company) [Internet Widgits Pty Ltd]:FEUP
Organizational Unit Name (eg, section) []:LEIC
Common Name (e.g. server FQDN or YOUR name) []:Tiago
Email Address []:up202304762@up.pt"

As we can see here
![alt text](image-1.png)

we then ran the command <code>openssl x509 -in ca.crt -text -noout
</code>

![alt text](image-2.png)

then we ran the command   <code>openssl rsa -in ca.crt -text -noout
</code>
![alt text](image-3.png) <br>
![alt text](image-4.png)


<h3>What part of the certificate indicates this is a CA’s certificate?</h3>
Here:
![alt text](image-5.png)
This means that the certificate belongs to a Certificate Authority
<h3> What part of the certificate indicates this is a self-signed certificate?</h3>
![alt text](image-6.png)
![alt text](image-7.png)
This shows that the issuer and the subject is the same therefore the certicate is self-assigned //complete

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

The values for this values can be found on the images above.
<h2> Task 2: Generating a Certificate Request for Your Web Server</h2>


We wrote the following comando to generate a CSR for www.tiago2025.com

<code>openssl req -newkey rsa:2048 -sha256 \
    -keyout server.key -out server.csr \
    -subj "/CN=www.tiago2025.com/O=Tiago 2025 Inc./C=US" \
    -passout pass:dees
</code>


which outputed this :![alt text](image-8.png)
//TODO ewxplain

Then we ran a similar code to add two alternative names.

<code>openssl req -newkey rsa:2048 -sha256 \
    -keyout server.key -out server.csr \
    -subj "/CN=www.tiago2025.com/O=tiago2025 Inc./C=US" \
    -passout pass:dees \
    -addext "subjectAltName = DNS:www.tiago2025.com,DNS:www.tiago2024A.com,DNS:www.tiago2025B.com"
</code>



which outputed:

![alt text](image-9.png)

We can ran the command 
<code>openssl req -in server.csr -text -noout
</code>
to see the extensions:

![alt text](image-10.png)


<h2> Task 3: Generating a Certificate for your server</h2>
We first uncooment the "copy_extensions" line in the "openssl.cnf".


we ran the command<code>openssl ca -config openssl.cnf -policy policy_anything \
-md sha256 -days 3650 \
-in server.csr -out server.crt -batch \
-cert ca.crt -keyfile ca.key</code>

outputing this :
![alt text](image-11.png)


<h2>Task 4: Deploying Certificate in an Apache-Based HTTPS Website</h2>