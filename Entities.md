# <ins>**Refills**</ins>

## `Speed Flip Refill`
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
A controller that sets a list of flags at the very very begging of level load or respawn.
Use this if you need to set a flag on respawn, its your best and most versatile option.

<ins>**PARAMETERS FOR THIS ENTITY:**</ins>
* `Flags`
  * The list of flags to set.
* `Value`
  * The value to set all of the flags to.
<br/>

## `Disable Quick Respawn Controller`
A controller that disables the players ability to speed up the death animation by pressing confirm.

<ins>**PARAMETERS FOR THIS ENTITY:**</ins>
* `Disable Flag`
  * Only disables quick respawn if this flag is set.
<br/>

## `Stylegrounds While Paused Controller`
A controller that forces all stylegrounds in the current scene to run and animate even when the game is paused.

<ins>**PARAMETERS FOR THIS ENTITY:**</ins>
* `Update Tag`
  * If provided, this controller will only affect stylegrounds with this tag.
  * If empty, this controller will just affect all of your stylegrounds.
<br/>

## `Debris Tweaks Controller`
A controller that adds features to tileset debris that the mapper can customize.

<ins>**PARAMETERS FOR THIS ENTITY:**</ins>
* `Alternate Fadeout`
  * When enabled, will cause all the debris in your map to no longer quickly darken black after spawning.
  * Debris will also fade out more nicely this way.
* `Wind Affected`
  * When enabled, will cause all the debris in your map to affected by the current wind.
<br/>

## `I Love Animated Tiles Controller`
A controller that, when present, will force literally any entity that renders a tileset, vanilla or modded, to also render that tiles animated tiles if it has any, and if the entity doesn't already render them.

<ins>**PARAMETERS FOR THIS ENTITY:**</ins>
* `None!`
  * It just works. :)