# <ins>**Logical Triggers**</ins>

## `Wait Until True Trigger`
<img width="293" height="177" alt="image" src="https://github.com/user-attachments/assets/447d1d81-bc0d-44fb-bd91-3defd1086eac" />\
When this trigger is activated, it will begin checking every frame for if a given Flag/Expression is true,  
and then when that Flag/Expression is finally true it will then, and only then, trigger whatever it's pointed at.
Supports Frost Helper Session Expressions!

<ins>**PARAMETERS FOR THIS TRIGGER:**</ins>
* `Flag`
  * The Flag/Expression this trigger is listening for.
* `Delay`
  * When `Flag` finally evaluates true, this trigger will wait this long before actually triggering anything.
* `One Use`
  * When enabled, will this trigger will only be activatable once.
  * I.E. It will still wait around for `Flag` to evaluate to true, it just won't ever start any new waiting during or after the first activation.
<br/>

## `Pulse Flag Trigger`
<img width="206" height="194" alt="image" src="https://github.com/user-attachments/assets/6126787a-e733-401f-b9ae-0f114cfb516d" />\
When this trigger is activated, it will enable a given flag for a given number of *frames*, and then afterwards disable the flag.

<ins>**PARAMETERS FOR THIS TRIGGER:**</ins>
* `Flag`
  * The flag to pulse.
* `Frames`
  * The number of *frames* to pulse `Flag` for.
* `Invert`
  * When enabled, the flag pulse will be inverted.
  * I.E. `Flag` will be *disabled* for `Frames` frames, and then afterwards enabled.
<br/><br/><br/><br/><br/>

# <ins>**Functional Triggers**</ins>

## `Cancel Death Trigger`
<img width="195" height="191" alt="image" src="https://github.com/user-attachments/assets/b008fc60-8212-4d52-b889-1350c0b839dc" />\
When this trigger is activated, it will attempt to "Unkill" the player and place them back at their current spawn point without the room reloading like normal.  
I.E. This trigger can't do anything if the death wipe has fully completed.  
That is when the level actually begins the process of resetting itself, and in this state nothing can be done.  
The window of time where this trigger can do anything is small, but this trigger is still crazy powerful in the correct circumstances.  
Most notably this can enable 24/7 safe teleportation of the player, for if you plan on teleporting the player to some music when they might be busy dying to your gameplay.

<ins>**PARAMETERS FOR THIS TRIGGER:**</ins>
* `Flag`
  * If provided, this trigger will only work if this flag is true. (and the player is currently dying)
* `Delay`
  * When this trigger is activated, it will wait this many *frames* before attempting to unkill the player.
* `Unregister Death In Stats`
  * If Enabled, and the player is successfully unkilled, this setting will fully strike the death from the records **entirely**.
  * Like it never happened at all.
<br/>

## `Message Webhook Trigger`
<img width="206" height="205" alt="image" src="https://github.com/user-attachments/assets/90dc1a31-af80-4598-b434-a86caa016016" />\
When this trigger is activated, it sends a specified message to a given discord webhook.

<ins>**PARAMETERS FOR THIS TRIGGER:**</ins>
* `Message`
  * The Message to send.
  * By default is treated as plaintext and will be sent verbatim.
* `User`
  * If Provided, Will attempt to ping a user in the server where the webhook is.
  * This parameter takes in the "User ID" of the person you want to ping.
  * To obtain this ID you'll have to enable developer mode on discord,  
after that just right click the persons name and look at the bottom of the list.
* `Webhook`
  * The URL of the discord webhook your trying to message.
  * I won't explain how to obtain this, if your tying to use this trigger you should already have this.
* `Dialog`
  * If Enabled, the trigger will read `Message` as an english.txt dialog ID, and will read from that ID if such ID exists.
* `Encrypted`
  * If Enabled, this trigger will treat the given webhook as if its encrypted and attempt to decrypt it.
  * To Encrypt a webhook, use the console command `EncryptWebHook`!
<br/>

## `Stop Interacting Trigger`
<img width="259" height="196" alt="image" src="https://github.com/user-attachments/assets/a289a40b-1bb6-442d-abd3-fc937990f44c" />\
When this trigger is activated, it will attempt to kick the player out of any bino/lookout they might be using.

<ins>**PARAMETERS FOR THIS TRIGGER:**</ins>
* `None!`
  * It just works. :)
<br/><br/><br/><br/><br/>

# <ins>**Joke Triggers**</ins>

## `DM tart Trigger`
<img width="188" height="186" alt="image" src="https://github.com/user-attachments/assets/276d2356-8284-46f7-aff5-c59fdf76a182" />\
When this trigger is activated, it will really for real send me a discord message on discord for real.  
This is essentially just a specialized version of the `Message Webhook Trigger`, but with a few extra features and guardrails.

<ins>**PARAMETERS FOR THIS TRIGGER:**</ins>
* `Identifier`
  * This is _intended_ to be name of the person sending this message, or at the very least the name of the map the message is coming from.
* `Message`
  * The message that will be _attempted_ to be sent to me.
  * This trigger has strict safeguards in place to avoid spamming or duplicate messages.
  * A message will only be sent if it is different that the last one sent of the entirely of your current *SAVE FILE*,  
meaning if you want to send the same message to me twice, you'll have to create an entirely new save file, or just send a different message first.
  * By default is treated as plaintext and will be sent verbatim.
* `Dialog`
  * If Enabled, the trigger will read `Message` as an english.txt dialog ID, and will read from that ID if such ID exists.
<br/>

## `Micheal Trigger`
<img width="186" height="184" alt="image" src="https://github.com/user-attachments/assets/30171134-ef6f-46eb-857b-2b2e3f6ef411" />\
Micheal  

<ins>**PARAMETERS FOR THIS TRIGGER:**</ins>
* `None!`
  * It just works. :)