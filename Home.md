This repository contains the modifications to IOR that are used at NERSC and are distributed as part of the APEX procurement.  The following branches exist as of March 2016:

- `master` - the principal stable branch with blastMode bits
- `blast` - LLNL IOR 3.0.1 + blastMode bits; used for the APEX distribution.  Should probably be renamed or something, because this branch is only retained for the APEX benchmarks' dependence on it.
- `posix-mmap` - experimental code that includes a read-only MMAP I/O backend

The modifications represented in this fork are [documented extensively on my research site](https://sites.google.com/a/lbl.gov/glennklockwood/blastmode-ior) (LBNL staff only).