# players

the player is more or less split in two: the controller and the pawn.

## controller

the controller contains non-gameplayer-related info, like name, steamid, and a handle to the pawn.

## pawn

the pawn contains most of the gameplay-relevant info, like health, position etc.
handles are similar to pointers, but are indexes into an array.
the pawn class has a very deep class hierarchy, with most important info being in 
`C_BaseEntity`, `C_BaseModelEntity`, and `C_CSPlayerPawn`.

## getting the player

all players are stored in the entity list.
how exactly the following snippet works escapes me, but it seems to work reliably.
entity list index `0..=64` contain the players (and probably some other entities as well).

```rust
pub fn get_client_entity(cs2: &CS2, index: u64) -> Option<u64> {
    let v1: u64 = cs2
        .process
        // entity list offset
        .read(cs2.offsets.interface.entity + 0x08 * (index >> 9) + 0x10);
    if v1 == 0 {
        return None;
    }
    let entity = cs2.process.read(v1 + 120 * (index & 0x1ff));
    if entity == 0 {
        return None;
    }
    Some(entity)
}
```

for a given controller, this snippet will return the pawn, if it exists.

```rust
fn get_pawn(cs2: &CS2, controller: u64) -> Option<u64> {
    let v1: i32 = cs2.process.read(controller + cs2.offsets.controller.pawn);
    if v1 == -1 {
        return None;
    }

    let v2: u64 = cs2
        .process
        .read(cs2.offsets.interface.player + 8 * ((v1 as u64 & 0x7fff) >> 9));
    if v2 == 0 {
        return None;
    }

    let entity = cs2.process.read(v2 + 120 * (v1 as u64 & 0x1ff));
    if entity == 0 {
        return None;
    }
    Some(entity)
}
```

## reading some info

now you have a player controller and pawn, like this:

```rust
struct Player {
    controller: u64,
    pawn: u64,
}
```

you can now read some data from it.
if you have a schema dump, you can search it for offsets, given a class and variable name.
let's take the player health.

### player health

the player health is stored in the integer variable named `m_iHealth` inside the `C_BaseEntity` class.
use either an external dumper (e.g. [cs2-analyzer](https://github.com/a2x/cs2-analyzer)), or an in-cheat schema dumper ([schema.rs](https://github.com/avitran0/deadlocked/blob/rust/src/schema.rs)) to get the correct offset.

because `C_BaseEntity` is a superclass of the player pawn class, we will use the pawn to read this value.

you can now read the player health, like this:

```rust
impl Player {
    pub fn health(&self, cs2: &CS2) -> i32 {
        cs2.process.read(self.pawn + cs2.offsets.pawn.health)
    }
}
```

## local player

the local player is always the player connected to your account.
when spectating, this does not change.
the view matrix, however, will get updated to respect that viewpoint.

it is a static variable, so you will need to find it by scanning a signature.
the signature will look something like this:

`48 83 3D ? ? ? ? 00 0F 95 C0 C3`

this is a sequence of bytes in hexadecimal, and the `?`s mark unknown data.
in this case, the four `?`s are a pointer to the local player.