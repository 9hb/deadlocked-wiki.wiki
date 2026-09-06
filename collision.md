checking if an enemy is visible through walls without reading server spotted flags requires raytracing against map geometry.

## reading collision from memory

instead of parsing vpk map files, deadlocked reads collision meshes directly from game memory (`vphys_world`).
the physics world contains bodies, hulls (`RnHull_t`), and meshes (`RnMesh_t`) which are read into a list of 3d triangles.

## bvh & tracing

testing thousands of triangles every frame is slow, so triangles are stored in a bounding volume hierarchy (bvh).
ray-triangle intersection is then tested against the bvh:

```rust
if bvh.ray_intersect(eye_pos, ray_dir, distance) {
    // ray hit a wall, player is hidden
    return false;
}
```
