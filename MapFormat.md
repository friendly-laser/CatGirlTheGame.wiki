### Map

- `Tile Layer Format` `XML` nothing else is supported

### Tilesets

You can have **only 1 tileset** per level.

Tileset's `tile width` and `tile height` **must be equal** to level's `tile width` and `tile height`.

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

### Tile layers

You are allowed to have **up to 4** tile layers.

If present, Layer 4 will be used as a *foreground* layer.

### Image layers

You are allowed to have unlimited number of image layers.

Each image layer **must** have a `scaleX` property ranging from 0 to 1, to determine it's parallax factor.

### Objects

- `Name` = `Start` - player starting position
- `collide` - apply collision to tiles, see `collide` Tile property
