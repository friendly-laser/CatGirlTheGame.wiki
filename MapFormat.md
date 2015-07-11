### Map

- `Tile Layer Format` = `XML` (default) supported
- `Tile Layer Format` = `CSV` supported, recommended
- `Tile Layer Format` = `Base64` **not supported**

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

#### `hit`

- `none` (default) - No hit response
- `bounce` - Bounce (spring?)
- `damage` - Damage (spikes, lava)

#### Animation

Animated tiles, made with "Tile Animation Editor" GUI are supported.

Alternatively, you can use the *deprecated* property-based format:

- `anim_delay` - number of seconds before next frame
- `anim_x` - number of tiles to move along on X axis
- `anim_y` - number of tiles to move along on Y axis

NOTE: If used, all three properties must be set.

### Tile layers

It is allowed to have any number of tile layers, but it is recommended to have **at least 2**.

Last layer will always be used as a *foreground* layer.

Layer visibility is respected -- hidden layers will not be shown in-game.

### Image layers

It is allowed to have unlimited number of image layers.

Each image layer **must** have a `scaleX` property ranging from 0 to 1, to determine it's parallax factor.

### Objects

- `Name` = `Start` - player starting position
- `Type` = `Actor` - spawn actor, `Name` **must** be a valid role name as specified in `roles.xml`
- `collide` - apply collision to tiles, see `collide` Tile property
- `hit` - apply hit response to tiles, see `hit` Tile property **not yet supported**