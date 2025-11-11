<h1>Enviroment Setuo</h1>
<h2>DNS Setup</h2>
<figure>
<img src=log7_1.png>
<figcaption><strong>Figure 1:</strong> Environment Setup</figcaption>
</figure>

<h2>Container Setup and Commands</h2>
<figure>
<img src=log7_2.png>
<figcaption><strong>Figure 2:</strong> Docker Usage</figcaption>
</figure>


<h1> Task 1: Posting a Malicious Message to Display an Alert Window</h1>
First we logged in with username="alice" and password="seedalice".
Then the following Javascript code in the "About me" section.
<figure>
<img src=l7_t3_1_!.png>
<figcaption><strong>Figure :</strong> Alert Code Snippet</figcaption>
</figure>

This is was was displayed :

<figure>
<img src=l7_t3_1.png>
<figcaption><strong>Figure :</strong> Setting Up the alert</figcaption>
</figure>

Then we opened an anonymous firefox session and clicked on the alice profile.

<figure>
<img src=l7_t3_3.png>
<figcaption><strong>Figure :</strong> Alert showing up</figcaption>
</figure>

This shows that the code was ran.


<h1>Task 2: Posting a Malicious Message to Display Cookies</h1>

We replaced the code in Alice's "About me" section with the following:
<figure>
<img src=l7_t3_4_1.png>
<figcaption><strong>Figure :</strong> User Cookies Code </figcaption>
</figure>


Then we opened an anonymous firefox session and clicked on the alice profile.

<figure>
<img src=l7_t3_4.png>
<figcaption><strong>Figure :</strong> User Cookies showing up</figcaption>
</figure>


This shows that //TODO

<h1> Task 3: Stealing Cookies from the Victim’s Machine</h1>

Then we change that code to :
<figure>
<img src=l7_t3_5_1.png>
<figcaption><strong>Figure :</strong> Stealing Cookies Code</figcaption>
</figure>

also opened the terminal 
Before entering the infected profile:
<figure>
<img src=l7_t3_5.png>
<figcaption><strong>Figure :</strong> Before entering the infected Profile</figcaption>
</figure>

After entering the infected profile:
<figure>
<img src=l7_t3_6.png>
<figcaption><strong>Figure :</strong> After entering the infected Profile</figcaption>
</figure>



<h1> Task 4: Becoming the Victim’s Friend
</h1>
We first saw how the add-friend HTTP request looked like.We looged as charlie and added Alice as our friend.
This is the request when we press the "Add Friend".

<figure>
<img src=l7_t4_1.png>
<figcaption><strong>Figure :</strong> HTTP Request</figcaption>
</figure>


With the url  being http://www.seed-server.com/action/friends/add?friend=56&__elgg_ts=1762880277&__elgg_token=33UtFRIKaE9dFBdUIrLWkA&

This means that the url follow the structure:  
"http://www.seed-server.com/action/friends/add?friend="+ id + ts + token


Then we pasted the provided template code in the "About me" of Sammys profile and changed the "sendurl" variable to http://www.seed-server.com/action/friends/add?friend=59+ts+token to be in the same format as the legit request.

The we logged as charlie who currently didn't have friends.
<figure>
<img src=l7_t4_2.png>
<figcaption><strong>Figure :</strong> Charlie friends</figcaption>
</figure>

and opened the samys profile,which added automaticaly samy as one of charlies friends
<figure>
<img src=l7_t4_3.png>
<figcaption><strong>Figure :</strong> Charlie friends</figcaption>
</figure>

This shows that the attack was sucessful.

The var "__elgg_ts" is the timestamp related to session/time, that helps preventing replay.
the "__elgg_token" is a anti CSRFT.The server checks the token to ensure that the request was made legit.
Without them an attacker could forge requests that would be accepted because the session cookie would be sent
The line "var ts="&__elgg_ts="+elgg.security.token.__elgg_ts; " was needed because for every

This attack is an <b>Stored XSS</b> because the script is stored in the sammy's profile and it's executed everytime an user enters sammys profile.