<h1>Enviroment Setup</h1>
<h2>DNS Setup</h2>
<figure>
<img src=.\images\log7_1.png>
<figcaption><strong>Figure 1:</strong> Environment Setup</figcaption>
</figure>

<h2>Container Setup and Commands</h2>
<figure>
<img src=.\images\log7_2.png>
<figcaption><strong>Figure 2:</strong> Docker Usage</figcaption>
</figure>


<h1> Task 1: Posting a Malicious Message to Display an Alert Window</h1>
First we logged in with username="alice" and password="seedalice".
Then the following Javascript code was inserted in the "About me" section.
<figure>
<img src=.\images\l7_t3_1_!.png>
<figcaption><strong>Figure 3:</strong> Alert Code Snippet</figcaption>
</figure>

This is what was displayed :

<figure>
<img src=.\images\l7_t3_1.png>
<figcaption><strong>Figure 4:</strong> Setting Up the alert</figcaption>
</figure>

Then we opened an anonymous firefox session and clicked on Alice's profile (infected profile).

<figure>
<img src=.\images\l7_t3_3.png>
<figcaption><strong>Figure 5:</strong> Alert showing up</figcaption>
</figure>

The code presented on the first figure ran because the "About Me" section was stored and rendered  without sanitization, meaning that the victim's browser interprets it like plain HTML and not text.


<h1>Task 2: Posting a Malicious Message to Display Cookies</h1>

We replaced the code in Alice's "About me" section with the following:
<figure>
<img src=.\images\l7_t3_4_1.png>
<figcaption><strong>Figure 6:</strong> User Cookies Code </figcaption>
</figure>


Then we opened an anonymous firefox session and clicked on the alice profile.

<figure>
<img src=.\images\l7_t3_4.png>
<figcaption><strong>Figure 7:</strong> User Cookies showing up</figcaption>
</figure>


This shows that the attacker's script ran in the victim's browser and can acess the "document.cookie" ,therefore the attacker was sucessfull.

<h1> Task 3: Stealing Cookies from the Victim’s Machine</h1>

Then we change thet code to :
<figure>
<img src=.\images\l7_t3_5_1.png>
<figcaption><strong>Figure 8:</strong> Stealing Cookies Code</figcaption>
</figure>

Also opened the terminal  before entering the infected profile:
<figure>
<img src=.\images\l7_t3_5.png>
<figcaption><strong>Figure 9:</strong> Before entering the infected Profile</figcaption>
</figure>

After entering the infected profile:
<figure>
<img src=.\images\l7_t3_6.png>
<figcaption><strong>Figure 10:</strong> After entering the infected Profile</figcaption>
</figure>

This confirms that when the victim loads the infected profile his cookies are sent to the attacker.

<h1> Task 4: Becoming the Victim’s Friend
</h1>
We first saw how the "add-friend" HTTP request looked like. We logged as Charlie and added Alice as our friend.
This is the request that was sent when we press the "Add Friend".

<figure>
<img src=.\images\l7_t4_1.png>
<figcaption><strong>Figure 11:</strong> HTTP Request</figcaption>
</figure>


With the url  being http://www.seed-server.com/action/friends/add?friend=56&__elgg_ts=1762880277&__elgg_token=33UtFRIKaE9dFBdUIrLWkA&

This means that the url follow the structure:  
"http://www.seed-server.com/action/friends/add?friend="+ id + ts + token


Then we pasted the provided template code in the "About me" of Sammy's profile and changed the "sendurl" variable to http://www.seed-server.com/action/friends/add?friend=59+ts+token to be in the same format as the legit request.

Then we logged as charlie who currently didn't have friends.
<figure>
<img src=.\images\l7_t4_2.png>
<figcaption><strong>Figure 12:</strong> Charlie friends</figcaption>
</figure>

And opened the Samy's profile,which added automatically Samy as one of Charlie's friends
<figure>
<img src=.\images\l7_t4_3.png>
<figcaption><strong>Figure 13:</strong> Charlie friends</figcaption>
</figure>

This shows that the attack was sucessfull.


Even with only the Editor Mode enabled, the attack remains possible.Because an attacker can still inject scripts through event handlers (e.g., onerror, onclick).

The variables" __elgg_ts" and "__elgg_token" are anti-CSRF values.
They must be included in every state-changing request, otherwise the server rejects the operation.
The script runs in the victim’s browser and therefore can read these values to later insert them into the forged request.
This makes the forged “add friend” request appear legitimate, even though the victim is not aware of it.

This attack is an <b>Stored XSS</b> because the script is stored in the Sammy's profile and it's executed everytime an user enters Sammy's profile. However it's also has an  <b>DOM-based </b> component because it uses the DOM(getElementById).