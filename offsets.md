offsets can either be found at runtime, or dumped beforehand.
cs2 uses schemas for most entity properties, and interfaces or signatures for the rest.

## signatures

some pointers are static and don't change often, but their address moves between game updates.
you can scan for a sequence of bytes to find them.

for example, the local player pointer:

`48 83 3D ? ? ? ? 00 0F 95 C0 C3`

or the view matrix:

`C6 83 ? ? 00 00 01 4C 8D 05`

because x86_64 uses relative addressing for instructions, you will need to resolve the displacement relative to the instruction pointer (`rip`).

```rust
pub fn get_relative_address(proc: &Process, instruction: usize, offset: usize, size: usize) -> usize {
    let rip = proc.read::<i32>(instruction + offset);
    instruction + size + rip as usize
}
```

## interfaces

source 2 libraries export a function called `CreateInterface`.
you can read its internal linked list to look up interfaces by name, like `GameResourceServiceClientV0` (which contains the entity list) or `InputSystemVersion0`.

## schemas

source 2 has its own schema system inside `libschemasystem.so`.
it holds class definitions, fields, and their offsets.
you can scan for the schema system pointer, walk the type scopes for `libclient.so`, and find any field offset dynamically (e.g. `m_iHealth` in `C_BaseEntity`).
