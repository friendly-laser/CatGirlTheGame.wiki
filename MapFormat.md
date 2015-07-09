### Map

- `Tile Layer Format` = `XML` nothing else is supported

### Tilesets

You can have any number of tilesets per level.

Tilesets' `tile width` and `tile height` *shall* be equal to level's `tile width` and `tile height`, but it is not a strict requirement.

### Tile properties

#### `collide`

- `none` (default) - No collision
- `wall` - Full collision
- `cloud` - Cloud tiles (one-way platform)
- `rfield` - Force field right (one-way door)
- `lfield` - Force field left (one-way door)

#### Animation

Either all three of those, either none should be present.

- `anim_delay` - number of seconds before next frame
- `anim_x` - number of tiles to move along on X axis
- `anim_y` - number of tiles to move along on Y axis

#### Proper animation

Animation available under Tiled "Tile Animation Editor" is not supported.

### Tile layers

It is allowed to have any number of tile layers, but it is recommended to have **at least 2**.

Last layer will always be used as a *foreground* layer.

### Image layers

It is allowed to have unlimited number of image layers.

Each image layer **must** have a `scaleX` property ranging from 0 to 1, to determine it's parallax factor.

### Objects

- `Name` = `Start` - player starting position
- `collide` - apply collision to tiles, see `collide` Tile property
