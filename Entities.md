# <ins>**Refills**</ins>

## `Speed Flip Refill`
<img width="204" height="187" alt="image" src="https://github.com/user-attachments/assets/22165297-48a3-43aa-b1dc-c9d3af54d24a" />\
A refill that, when collected, gives the player one Speed Flip refill charge.  
When the player has a Speed Flip refill charge, the next time the player attempts to jump whilst mid air, their jump will be eaten and instead will be replaced by having their current _**vertical**_ speed inverted.

<ins>**PARAMETERS FOR THIS ENTITY:**</ins>
* `Respawn Time`
  * The time it takes for this refill to respawn after being collected.
* `Extra Multiplier`
  * When you use a Speed Flip refill charge, this tiny multiplier is tacked onto the end to ensure the player ends up at correct height at the end of their speed flip.  
  * This was exposed to the mapper for fun so you can go silly with it if you want.
* `Disable Ambient Effects`
  * When enabled, disables bloom and particles for this refill.
* `Disable Collect Effects`
  * When enabled, disables collect sounds and particles for this refill.
* `One Use`
  * When enabled, makes this refill one use only.
<br/>

## `Jesus Refill`
<img width="178" height="139" alt="image" src="https://github.com/user-attachments/assets/e9123818-c2c2-431e-a065-c443c8016bd8" />\
A Refill that, when collected, gives the player one Jesus refill charge.  
When a player has a Jesus refill charge, the next time the player dies they will have the ability to dash out of their dead body and thus reviving themselves.  
The player is not forced to use this charge and will still die if they don't dash.

<ins>**PARAMETERS FOR THIS ENTITY:**</ins>
* `Respawn Time`
  * The time it takes for this refill to respawn after being collected.
* `Disable Quick Respawn`
  * When enabled, disables the players ability to speed up the death animation by pressing confirm.
  * Removes the risk of auto-piloting the death animation and forgetting you have a refill charge.
* `Unregister Death In Stats`
  * If Enabled, and the player is successfully dashes out of their dead body, this setting will fully strike the death from the records **entirely**.
  * Like it never happened at all.
* `One Use`
  * When enabled, makes this refill one use only.
<br/><br/><br/><br/><br/>

# <ins>**Controllers**</ins>

## `Flags On Awake Controller`
<img width="193" height="144" alt="image" src="https://github.com/user-attachments/assets/6207c3a6-7cb3-4538-9150-68b5c28df01c" />\
A controller that sets a list of flags at the very very beginning of level load or respawn.
Use this if you need to set a flag on respawn, its your best and most versatile option.

<ins>**PARAMETERS FOR THIS ENTITY:**</ins>
* `Flags`
  * The list of flags to set.
* `Value`
  * The value to set all of the flags to.
<br/>

## `Disable Quick Respawn Controller`
<img width="223" height="161" alt="image" src="https://github.com/user-attachments/assets/00279bca-a145-4d09-a1dd-7eb8ffd0a997" />\
A controller that disables the players ability to speed up the death animation by pressing confirm.

<ins>**PARAMETERS FOR THIS ENTITY:**</ins>
* `Disable Flag`
  * Only disables quick respawn if this flag is set.
<br/>

## `Stylegrounds While Paused Controller`
<img width="225" height="161" alt="image" src="https://github.com/user-attachments/assets/7a98f585-4956-4b22-ab57-1aedbc0671c8" />\
A controller that forces all stylegrounds in the current scene to run and animate even when the game is paused.

<ins>**PARAMETERS FOR THIS ENTITY:**</ins>
* `Update Tag`
  * If provided, this controller will only affect stylegrounds with this tag.
  * If empty, this controller will just affect all of your stylegrounds.
<br/>

## `Debris Tweaks Controller`
<img width="223" height="143" alt="image" src="https://github.com/user-attachments/assets/484a24bb-961a-42b6-96a1-40e5d5d2f3f8" />\
A controller that adds features to tileset debris that the mapper can customize.

<ins>**PARAMETERS FOR THIS ENTITY:**</ins>
* `Alternate Fadeout`
  * When enabled, will cause all the debris in your map to no longer quickly darken black after spawning.
  * Debris will also fade out more nicely this way.
* `Wind Affected`
  * When enabled, will cause all the debris in your map to affected and pushed around by the current wind.
* `Player Affected`
  * When enabled, will cause all the debris in your map to affected and pushed around by the player
<br/>

## `I Love Animated Tiles Controller`
<img width="220" height="167" alt="image" src="https://github.com/user-attachments/assets/3b9154dc-a310-4273-9d87-59eea3bdd07d" />\
A controller that, when present, will force literally any entity that renders a tileset, vanilla or modded, to also render that tiles animated tiles if it has any, and if the entity doesn't already render them.

<ins>**PARAMETERS FOR THIS ENTITY:**</ins>
* `None!`
  * It just works. :)