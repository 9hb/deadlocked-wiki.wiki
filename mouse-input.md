writing view angles into memory directly can get detected or mess with prediction.
instead, we simulate physical mouse movements using the linux `uinput` kernel module.

## uinput setup

`/dev/uinput` lets userspace programs create virtual input devices.
by default it requires root, but you can set up a udev rule to allow users in the `uinput` group to access it:

```bash
# /etc/udev/rules.d/99-uinput.rules
KERNEL=="uinput", MODE="0660", GROUP="uinput", OPTIONS+="static_node=uinput"
```

## moving the mouse

once the virtual mouse is created, you send relative movement events (`EV_REL` with `REL_X` and `REL_Y`):

```rust
pub fn move_relative(&mut self, dx: i32, dy: i32) {
    let events = [
        InputEvent { event_type: EV_REL, code: REL_X, value: dx },
        InputEvent { event_type: EV_REL, code: REL_Y, value: dy },
        InputEvent { event_type: EV_SYN, code: SYN_REPORT, value: 0 },
    ];
    self.write_events(&events);
}
```

## angles to pixels

to convert angle deltas (yaw and pitch) to mouse pixels, divide by your sensitivity and the engine m_yaw factor:

```rust
let sensitivity = get_sensitivity() * fov_multiplier;
let dx = -yaw_delta / (sensitivity * 0.022);
let dy = pitch_delta / (sensitivity * 0.022);
```
