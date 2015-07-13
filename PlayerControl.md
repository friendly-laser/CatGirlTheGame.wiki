# Running

Main formula:
`speed = x_axis * max_speed`

`x_axis` is a virtual axis, ranging from 0 to 1 (in practice, it's -1 to 0 to 1, but it doesn't matter for our example).

`max_speed` is determined by player state, i.e. it can be '5' for ground and '3' for air-control.

## Virtual Axis

The virtual axis moves over time from *current value* to *intent value*, and is controlled by 4 parameters:

- `release` - speed for falling back to 0
- `gain` - speed for rising to `gain_knee`
- `gain_knee` - arbitrary threshold value (0 to 1, i.e. 0.5)
- `attack` - speed for rising to 1, after `gain_knee` was reached

```
0                    gain_knee      1
|....................|..............|
gain----------------> attack-------->
<-----------------------------release
```

`attack`, `release` and `gain` speeds are expected in `1s / N` format, i.e. attack speed of "4" means `1sec / 4 = 0.25ms`, meaning it will take `0.25ms` to reach *intent value*. Fractional speeds are accepted, i.e. attack speed of "0.25" would, as expected, be evaluated as `1sec / 0.25 = 4`, meaning it will take 4 seconds to reach *intent value*.

For buttons, *intent value* is always 0 or 1.

For analog sticks, *intent value* may range from 0 to 1.

## Walk Speed

We have different walk speeds for different player states. Currently supported states are:
- *walk* - player is on the ground (corresponds to *walk* and *idle* animations)
- *jump* - player is preparing the jump (corresponds to *jump* animation)
- *rise* - player is in the air, moving up (corresponds to *rise* and *vrise* animations)
- *fall* - player is in the air, falling down (corresponds to *fall* animation)
- *land* - player just landed (corresponds to *land* animation)

Those values are in honest PIXELS-PER-FRAME units.