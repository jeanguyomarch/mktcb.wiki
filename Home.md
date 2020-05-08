# In a few words

[Trusted Computed Base][1] (or TCB) is the essential core components of a
system, critical to its security. In `mktcb`, we implicitely refer to software
components, such as the bootloader (e.g. [U-Boot][2]) or kernels (e.g.
[Linux][3]). This project aims at easily storing and using TCB configurations to rebuild them either as releases are published or to rebuild the binary from scratch. The key in the process being *reproducibility* and *traceability*.

# Resources

- [[File System Reference|File-System-Reference]]: understand how to use the library and what `mktcb` does with the file system.
- [[Configuration Reference|Configuration-Reference]]: learn what to write in configuration files.


[1]: https://en.wikipedia.org/wiki/Trusted_computing_base
[2]: https://www.denx.de/wiki/U-Boot
[3]: https://www.kernel.org/
