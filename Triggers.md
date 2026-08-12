# <ins>Logical Triggers</ins>

## `Wait Until True Trigger`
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
When this trigger is activated, it will enable a given flag for a given number of *frames*, and then afterwards disable the flag.

<ins>**PARAMETERS FOR THIS TRIGGER:**</ins>
* `Flag`
  * The flag to pulse.
* `Frames`
  * The number of *frames* to pulse `Flag` for.
* `Invert`
  * When enabled, the flag pulse will be inverted.
  * I.E. `Flag` will be *disabled* for `Frames` frames, and then afterwards enabled.
<br/><br/><br/>

# <ins>Functional Triggers</ins>

## `Cancel Death Trigger`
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
  * It never happend.
<br/>

## `Message Webhook Trigger`
When activated, sends a given message to a discord webhook.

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
  * If Enabled, the trigger will read `Message` as an english.txt dialog ID, and will read from that if such ID exists.
<br/>

## `Stop Interacting Trigger`
Allan please add details  

<ins>**PARAMETERS FOR THIS TRIGGER:**</ins>
* `None!`
  * It just works. :)
<br/><br/><br/>

# <ins>Joke Triggers</ins>

## `DM tart Trigger`
Allan please add details  

<ins>**PARAMETERS FOR THIS TRIGGER:**</ins>
* `Identifier`
  * E
* `Message`
  * E
* `Dialog`
  * E
<br/>

## `Micheal Trigger`
Micheal  

<ins>**PARAMETERS FOR THIS TRIGGER:**</ins>
* `None!`
  * It just works. :)