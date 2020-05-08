`mktcb` relies on configuration files that are written in [TOML][1]. See the [[File System Reference|File-System-Reference]] for details on where to find these files.

# Target Configuration

Targets are provided to `mktcb` through the `--target` (`-t`) option. They contain the following fields:

## `toolchain`: string, required

This value must be the [stem][2] of a TOML toolchain configuration file residing in the `LIBRARY/toolchains` directory. To give a concrete example, if the target contains the field:

```toml
toolchain = "my-toolchain"
```

then the file `LIBRARY/toolchains/my-toolchain.toml` **must** exist.

## `name`: string, required

This value should be a textual description of the target, which may be displayed to a user.
For example:

```toml
toolchain = "NanoPi-R1
```

## `linux`: object, optional

This is an object that contains one or several items. They are described after the following example.

Example:

```toml
[linux]
version = "5.4"
config = "my-linux-config"
```

### `version`: string, required

Provides the major and minor version of the Linux kernel, with the format `X.Y`, where `X` is the major version and `Y` the minor. Note that every kernel has a version `X.Y.Z`, where `Z` is the micro version, used to provide support only (no new feature).
As `mktcb` aims at providing the **latest stable** version, you should use the `X.Y` format, and let the `.Z` version being automatically retrieved.


### `config`: string, optional

If set, this should be the [filename][3] of the Linux Kconfig file that shall be used when compiling the kernel.
In that case, it is automatically copied as the `.config` file in the build directory of the kernel after it has been downloaded. It will never be copied again, unless you call `mktcb` with the `--reconfigure` option, which overwrites the `.config` with the file written in the configuration.
If we take the example aforementioned, the file `LIBRARY/configs/linux/5.4/my-linux-config` **must** exist.



## `uboot`: object, optional

This is an object that contains one or several items. They are described after the following example.

Example:

```toml
[uboot]
version = "2020.04"
config = "my-linux-config"
```

The `version` and `config` parameters have the same meaning than for the `linux` object. Note however that U-Boot does not have the same release versioning than Linux, so you must write the exact version, not a major-minor pair.


# Toolchain Configuration

A toolchain file describes... well... a toolchain to ease cross-compilation 

## `url`: string, required

This is just the plain URL to a *compressed tar archive* containing the toolchain. Please note that we expect, the  decompression of the archive to result in a single directory which name is the stem of the archive. More clearly, if the archive is named `toolchain.tar.bz2`, you expect the result of `tar -xf toolchain.tar.bz2` to yield the directory `toolchain/`.

## `cross_compile`: string, required

This is the path, relative to the directory containing the toolchain that points to the toolchain binaries if we append their names to it. More clearly, to find the `gcc` cross-compiler that resides at path `toolchain/bin/arm-buildroot-linux-gnueabihf-gcc` where `toolchain/` is the directory containing the toolchain, the value of the `cross_compile` field is `bin/arm-buildroot-linux-gnueabihf-`.

This value will be used to feed the `CROSS_COMPILE` variable used by Linux and U-Boot. 

## `linux_arch`: string, required

This is the architecture code name that the `ARCH` variable understands when building Linux.


## `uboot_arch`: string, required

This is the architecture code name that the `ARCH` variable understands when building U-Boot. Note that in practise it is identical to the one used by Linux (`linux_arch`).

## `debian_arch`: string, required

When building a Debian meta-package of the kernel, this is the name of the Debian architecture. This is usually a bit more refined than the `linux_arch`. You must use one of the [architectures supported by Debian][4].


[1]: https://github.com/toml-lang/toml
[2]: https://en.cppreference.com/w/cpp/filesystem/path/stem
[3]: https://en.cppreference.com/w/cpp/filesystem/path/filename
[4]: https://wiki.debian.org/SupportedArchitectures