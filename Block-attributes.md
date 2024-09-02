List of attributes for blocks. <br>
Note: Most code editors will get mad if you use hexadecimal as a value, but they're safe to ignore. I've been wanting to make a VS Code extension to fix this, but I haven't figured it out yet.

The format for this page is:
* `json key`<br>
Default: `default json value`<br>
Format: `json data type` / Can be: `list`, `of`, `values`<br>
Description of attribute<br>

## Attributes
* `rotation` <br>
Default: `no_rotation`

* `breakingPower` <br>
Default: `0`

* `hardness` <br>
Default: `1` <br>
Decimals, i.e. `0.1`, are allowed.<br>
Supposedly how long it takes to break a block in seconds, but as of right now, blocks break instantly so it doesn't seem to be used. Still worth assigning for forwards compatibility. See the base game for average values.

* `class` <br>
Default: `stone`<br>
Can be: `wood`, `stone`, `sand`, `unbreakable`, `leaf`, `fluid`, or `air`.<br>
Supposedly affects if a block is breakable and what tool is most effective / lets you break it. Doesn't seem to do anything right now. Unbreakable blocks are still breakable. Worth assigning for forwards compatibility.

* `emittedLight` <br>
Default: `0`<br>
Format: Hexadecimal sun + RGB, i.e.: `0xssrrggbb`<br>
How much light the block emits and what color it is.<br>
Example that emits orange light: `"emittedLight" : 0x00ff8000`

* `absorbedLight` <br>
Default: `0xffffff`<br>
Format: Hexadecimal RGB, i.e.: `0xrrggbb`<br>
If the block is transparent, it'll let this color of light through more than other colors.<br>
Example that lets mostly green light through: `"absorbedLight" : 0x06080008`

* `degradable` <br>
Default: `false`

* `selectable` <br>
Default: `true`

* `solid` <br>
Default: `true`

* `gui` <br>
Default: `none`

* `transparent` <br>
Default: `false`

* `collide` <br>
Default: `true`<br>
If the player can collide with the block.

* `alwaysViewThrough` <br>
Default: `false`

* `viewThrough` <br>
Default: `false`<br>
Set this to true if your model isn't a cube, or if the texture contains transparent parts. If you don't, the game will cull adjacent faces and you'll be able to see through them. 

* `hasBackFace` <br>
Default: `false`