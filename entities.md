besides players, other game objects like c4, smokes, and dropped weapons are also stored in the entity list.
most of them inherit from `C_BaseEntity`.

## getting entity position

every entity with a physical presence has a scene node (`m_pGameSceneNode`).
you can read the position like this:

```rust
pub fn position(cs2: &CS2, entity: usize) -> Vec3 {
    let node: usize = cs2.process.read(entity + cs2.offsets.entity.game_scene_node);
    cs2.process.read(node + cs2.offsets.game_scene_node.origin)
}
```

## planted c4

planted c4 has the class `C_PlantedC4`.
it has a few useful variables for bomb timer esp:

- `m_flC4Blow`: game time when the bomb explodes
- `m_flDefuseCountDown`: game time when the current defuse will finish
- `m_bBeingDefused`: whether someone is currently defusing

subtracting the current game time from `m_flC4Blow` gives the remaining time in seconds.

## smokes

smoke grenades use `C_SmokeGrenadeProjectile`.
the `m_bDidSmokeEffect` boolean turns true once the smoke blooms.
writing `1` to it prevents the smoke cloud from rendering.
