 ## 1. Predictions vs results

| | hello_dynamic | hello_static |
|---|---|---|
| Size (my guess) | no guess, did not know how to estimate | no guess |
| Size (actual) | 12,624 bytes (~12 KB) | 3,366,080 bytes (~3.2 MB) |
| `file` output | hello_dynamic: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=44303529f7089d13b38d5a5e562a229a204598b0, for GNU/Linux 3.2.0, not stripped | hello_static:  ELF 64-bit LSB executable, x86-64, version 1 (GNU/Linux), statically linked, BuildID[sha1]=76517113bea57b3b60c62c6a44ba0bc4a507af69, for GNU/Linux 3.2.0, with debug_info, not stripped, too many notes (256) |
| `ldd` output | linux-vdso.so.1, libc.so.6 => /lib64/libc.so.6, /lib64/ld-linux-x86-64.so.2 | not a dynamic executable |

Static is ~267x bigger. `ldd` lists three entries: the vdso (injected by the
kernel, not a file), libc itself, and the loader. Estimating size means
reasoning about what gets copied in; I can measure it with `ls -l`.

Running readelf -d to see the shared libraries required gave the following output:

user:~/systems-notes/c/experiments/compilation_pipeline$ readelf -d hello_dynamic | grep NEEDED
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
user:~/systems-notes/c/experiments/compilation_pipeline$ readelf -d hello_static | grep NEEDED


## 2. Why is the static binary bigger? Where does printf live?

Static: the linker copies the printf code, and everything printf depends on,
from the glibc archive into my executable at link time. Every different
program built this way carries its own copy.
Dynamic: my executable only records "I need printf from libc.so.6". The code
stays in the single libc.so.6 file on disk. At startup the loader maps that
file into the process, and the kernel pulls in pages as they are first used.
All processes using libc share the same physical code pages. Only libc's
writable data pages are private to each process.

## 3. What does "not a dynamic executable" tell me?

The binary has no external library dependencies, so there is nothing for a
loader to do. For a dynamic binary the kernel first starts the loader
(ld-linux), which finds and maps the libraries, fills in the GOT slots with
addresses, and only then jumps to the program. A static binary skips all that
and starts running at its own entry point.

## 4. Tradeoffs

Dynamic - good: smaller files, libc code shared in RAM across different
programs, and a libc security patch needs only the library replaced.
Dynamic - bad: startup work for the loader, and the target machine needs
compatible library versions (a binary built against a newer glibc can fail
with "GLIBC_2.xx not found").
Static - good: self-contained, no library lookup at startup, easy to copy to
another machine with the same CPU architecture and a compatible kernel.
Static - bad: large files, duplicate libc code across different programs, and
a libc patch means relinking, rebuilding and redistributing every program.
