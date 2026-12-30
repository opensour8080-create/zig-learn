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


## Language features 

 - ```@``` - compiler built-in functions. They are perfomed by the compiler itself, rather by ordinary code.

- ```!void``` - it is type void with error union. We dont have operator return -1; (or 1). !void just simplefies the coding process. 

 - ```.{...}``` - box for data(tuple or strucure).

 - ```const``` name = @import("library-name");  -  syntax specific by Zig. std(standart library modules) - a collection of built-in data structures, allocators, I/O tools, OS buildings and another things. We using variable because in Zig no concept of modules or preprocessors. Any zig-file - it is structure, @import("...") -  its a compiler function, that returns type of this structure, also because of this we using const(structure must need be fixed before the file willif launched).

This rouhtly what the structure "std":

```text
std (std.zig) — Zig 0.16+ / 0.17+
├── Io/                     # Unified I/O, files, networking & async (replaces std.io & std.fs)
│   ├── Dir.cwd()           # Current working directory (replaces std.fs.cwd())
│   ├── File.stdout()       # Standard output stream (replaces std.io.getStdOut())
│   ├── File.stdin()        # Standard input stream (replaces std.io.getStdIn())
│   ├── Reader / Writer     # New streaming interfaces (replaces GenericReader/AnyReader)
│   ├── Threaded            # Synchronous/threaded I/O backend
│   └── Evented             # Experimental event-loop I/O backend
├── process/                # Process & entry-point context
│   ├── Init                # "Juicy Main" struct injected into main(init: std.process.Init)
│   ├── Args                # Non-global command-line arguments
│   └── Environ             # Non-global environment variables
├── debug/                  # Debugging and diagnostics
│   ├── print()             # Quick stderr console output (no Io instance needed)
│   └── assert()            # Runtime/comptime condition checks
├── mem/                    # Memory and slice utilities
│   ├── Allocator           # Generic allocator interface
│   ├── eql()               # Compare slices/strings for equality
│   └── find()              # Substring/element search (renamed from indexOf)
├── heap/                   # Heap memory allocators
│   ├── DebugAllocator      # Renamed from GeneralPurposeAllocator
│   ├── ArenaAllocator      # Fast bump allocator for batch freeing
│   └── smp_allocator       # High-performance multi-threaded allocator
├── math/                   # Mathematical functions
│   ├── sqrt()
│   └── maxInt()
├── json/                   # JSON parsing and serialization
├── ArrayList               # Unmanaged dynamic array (re-exported to std root)
├── Deque                   # Double-ended queue (added in 0.16)
└── StringHashMap           # Hash map with string keys (re-exported to std root)
```


