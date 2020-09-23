# In a few words

[Trusted Computed Base][1] (or TCB) is the essential core components of a
system, critical to its security. In `mktcb`, we implicitely refer to software
components, such as the bootloader (e.g. [U-Boot][2]) or kernels (e.g.
[Linux][3]). This project aims at easily storing and using TCB configurations to rebuild them either as releases are published or to rebuild the binary from scratch. The key in the process being *reproducibility* and *traceability*.

# Resources

- [[File System Reference|File-System-Reference]]: understand how to use the library and what `mktcb` does with the file system.
- [[Configuration Reference|Configuration-Reference]]: learn what to write in configuration files.

# A concrete example

As an illustrative example, we will use the [example library][4] as a basis. We will use one target: the [nanopi-r1][5]. The goal is to regularly generate a debian package of the Linux kernel.

The following command, if run from the top source directory of `mktcb` (assuming `mktcb` is in your `PATH`) will fetch the latest Linux revision corresponding to the version written in the configuration for the nanopi-r1. It will then generate the `linux-image` debian package, generated from the sources of Linux.

```
mktcb -L examples -t nanopi-r1 linux --fetch --make bindeb-pkg
```

Note that the job of `mktcb` stops here. You may want to have a look at dedicated tools, such as [reprepro][6] to handle the generated artifacts.


[1]: https://en.wikipedia.org/wiki/Trusted_computing_base
[2]: https://www.denx.de/wiki/U-Boot
[3]: https://www.kernel.org/
[4]: https://github.com/jeanguyomarch/mktcb/tree/master/examples
[5]: https://github.com/jeanguyomarch/mktcb/blob/master/examples/targets/nanopi-r1.toml
[6]: https://wiki.debian.org/DebianRepository/SetupWithReprepro
[7]: http://wiki.friendlyarm.com/wiki/index.php/NanoPi_R1