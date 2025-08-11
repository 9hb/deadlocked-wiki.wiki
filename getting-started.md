# getting started

there are a few steps needed to start hacking cs2 on linux.

## reading memory

first off, you need to actually read some memory.
there are two main ways to do this: using `/proc/{pid}/mem`, and the [`process_vm_readv`](https://www.man7.org/linux/man-pages/man2/process_vm_readv.2.html) syscall.
performance-wise, these two are very similar, but for security, you should choose `process_vm_readv` if available.

## pid

you will also need the pid of the counter-strike 2 process.
you can iterate through all processes in `/proc` and look for an executable named `cs2`.

## library base addresses

to know where in memory the data is actually stored, you will need to locate the libraries that the game uses.
the most used one is the client library (`libclient.so`).
to locate where they are loaded into memory, you will need to parse the [`/proc/{pid}/maps`](https://www.man7.org/linux/man-pages/man5/proc_pid_maps.5.html) file.
it's a line-based file, with a line having the following pattern:

`{start}-{end} {rwxp} {offset} {device} {inode} {pathname}`

for our purposes, only start and pathname are important.
you will need to find a line which contains the library name as the filename in the path, and then read the start address (in hexadecimal).

## putting it all together

now that you have all required info, you can start actually reading game data.