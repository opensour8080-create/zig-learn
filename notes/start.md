# Zig 

Zig - this is a compiled system-software programming language. 

It looks a lot like C and some people think, that in future Zig will replace C.
As of 2026-2027 it is unstable (he need verion 1.0.0 in order to be used in IT-companies like Rust).


It's syntax is quite simple and understanding. Many programmers loves this programming language simplicity and obviousness. 

## First programm in Zig:

```zig
const std = @import("std");

pub fn main() !void
{
    std.debug.print("Hello, World", .{});
}
```


>[!Language features] 
>
> - ```@``` - compiler built-in functions. They are perfomed by the compiler itself, rather by ordinary code.
>
>- ```!void``` - it is type void with error union. We dont have operator return -1; (or 1). !void just simplefies the coding process. 
>
> - ```.{...}``` - box for data(tuple or strucure).
>
> - ```const``` name = @import("library-name");  -  syntax specific by Zig. std(standart library modules) - a collection of built-in data structures, allocators, I/O tools, OS buildings and another things. We using variable because in Zig no concept of modules or preprocessors. Any zig-file - it is structure, @import("...") -  its a compiler function, that returns type of this structure, also because of this we using const(structure must need be fixed before the file willif launched).

This rouhtly what the structure "std":

```std (std.zig)
├── debug/                  # Debugging and diagnostics
│   ├── print()             # Quick console output
│   └── assert()            # Runtime/comptime condition checks
├── fs/                     # File system operations
│   ├── cwd()               # Current working directory
│   └── File                # File handling and I/O
├── io/                     # Input/output streams
│   ├── getStdOut()         # Standard output stream
│   └── getStdIn()          # Standard input stream
├── mem/                    # Memory and slice utilities
│   ├── Allocator           # Generic allocator interface
│   └── eql()               # Compare slices/strings for equality
├── heap/                   # Heap memory allocators
│   ├── GeneralPurposeAllocator
│   └── ArenaAllocator
├── math/                   # Mathematical functions
│   ├── sqrt()
│   └── maxInt()
├── json/                   # JSON parsing and serialization
├── net/                    # Networking and sockets
├── ArrayList               # Re-exported to std root (from array_list.zig)
└── StringHashMap           # Re-exported to std root (from hash_map.zig)
```



