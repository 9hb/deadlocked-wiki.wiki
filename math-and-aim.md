here is the math behind transforming 3d positions onto your screen and aiming at players.

## world to screen

world-to-screen transforms a 3d world position into 2d screen pixel coordinates using the game's view matrix (a 4x4 matrix).

```rust
pub fn world_to_screen(pos: &Vec3, vm: &Mat4, size: Vec2) -> Option<Vec2> {
    let w = vm.w_axis.x * pos.x + vm.w_axis.y * pos.y + vm.w_axis.z * pos.z + vm.w_axis.w;
    if w < 0.001 {
        return None;
    }

    let x = vm.x_axis.x * pos.x + vm.x_axis.y * pos.y + vm.x_axis.z * pos.z + vm.x_axis.w;
    let y = vm.y_axis.x * pos.x + vm.y_axis.y * pos.y + vm.y_axis.z * pos.z + vm.y_axis.w;

    let half = size * 0.5;
    Some(Vec2::new(
        half.x + 0.5 * (x / w) * size.x + 0.5,
        half.y - 0.5 * (y / w) * size.y + 0.5,
    ))
}
```

## calculating angles

to look at a target position from your eye position, calculate yaw and pitch from the direction vector:

```rust
pub fn angles_from_vector(forward: &Vec3) -> Vec2 {
    let yaw = forward.y.atan2(forward.x).to_degrees();
    let pitch = (-forward.z)
        .atan2(Vec2::new(forward.x, forward.y).length())
        .to_degrees();
    Vec2::new(pitch, yaw)
}
```

## recoil (rcs)

when shooting, weapon recoil adds punch angles to your view.
this is stored in `m_pAimPunchServices`.
in source 2, you have to multiply this value by 2.0 to get degrees:

```rust
let punch = player.aim_punch(cs2) * 2.0;
```

subtracting the new punch from the previous punch gives the delta to move the mouse against.
