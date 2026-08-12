# <ins>Attributes</ins>

## **`<mint.playerDistanceFade/>`**
When applied to a decal, that decals transparency will from then on be determined by the its distance from the player and 2 radii set by the mapper.

<ins>**PARAMETERS FOR THIS ATTRIBUTE:**</ins>
* `innerRadius` - Default Float: `50.0`
  * When the player is fully inside the inner radius, the decal will be fully visible.
  * When moving between this to the outer radius, the decals transparency will interpolate linearly from visible to transparent.
* `outerRadius` - Default Float: `80.0`
  * When the player is fully outside the outer radius, the decal will be fully transparent.
  * When moving between this to the inner radius, the decals transparency will interpolate linearly from transparent to visible.
* `fadeOut` - Default Boolean: `false`
  * When set to true, fully inverts how the attribute works.
  * Being inside the inner radius makes the decal transparent, and being outside the outer radius makes the decal visible.
* `deathBehaivor` - Default Enum: `staySame`
  * Defines how this decal reacts when the player dies.
  * This attribute has three settings:
    * `staySame`  
    When the player dies, this decal freezes at it's current transparency until the player has fully respawned.
    * `snapTo`  
    When the player dies, this decal snaps to the transparency it should have if the player was outside its outer radius.
    * `fadeOut`  
    When the player dies, this decal fades _from_ `staySame` _to_ `snapTo` over 1 second.
* `deathFadeSpeedMultiplier` - Default Float: `1.0`
  * A multiplier to how fast this decal fades out when the player dies.
  * Only does anything if `deathBehaivor` is set to `fadeOut`
<br>

## **`<mint.clockHand/>`**
When applied to a decal, that decal will begin to rotate and tick just like the second hand of a clock would, based on several parameters.

<ins>**PARAMETERS FOR THIS ATTRIBUTE:**</ins>
* `alwaysUpdate` - Default Boolean: `false`
  * E
* `randomStart` - Default Boolean: `false`
  * E
* `backwards` - Default Boolean: `false`
  * E
* `stopNumber` - Default Integer: `12`
  * E
* `tickSpeed` - Default Float: `1.0`
  * E
* `delay` - Default Float: `0.1`
  * E
* `allowTickFlag` - Default String: ` `
  * E
* `easingFunction` - Default Enum: `Linear`
  * E