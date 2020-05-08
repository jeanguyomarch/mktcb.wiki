`mktcb` operates on three distinct directories that may reside anywhere on the filesystem, as long as the user has the right permissions. This page explains how this program expects to find the filesystem and how it will use it.

# The download directory

Part of `mktcb`'s job is to download sources. It places them in the *download directory*, which can be specified to the command-line program through the `--download-dir` (`-D`) option. It will be automatically created on demand, and never removed. The user must have read and write permissions.

# The build directory

Once `mktcb` has downloaded sources in the *download directory*, it may compile them. The build artifacts are automatically placed in the *build directory*. It can be specified to the command-line program through the `--build-dir` (`-B`) option. It will be automatically created on demand, and never removed. The user must have read and write permissions (maybe execute as well ?)

# The library directory

This is definitely the meat behind `mktcb`. It is advised to users that they keep their library directory under version control and specify its path to the command-line program through the `--library` (`-L`) option. It contains every configuration files necessary to re-build from scratch, with full reproducibility, a component of the trusted computing base.
You can see and example of library in the [examples/](https://github.com/jeanguyomarch/mktcb/tree/master/examples) directory of the project.

## LIBRARY/configs

The `configs/` directory within the library shall contain, for each component of the trusted computing base the **full** configurations necessary to build it. There are currently two components : [Linux][2] and [U-Boot][1]. Given that `X.Y` represent their **version** without the last part (e.g. `5.4` for the `5.4.z` kernel), this directory expects to be shaped as follows:

- `LIBRARY/configs/linux/X.Y/CONFIG_FILE`
- `LIBRARY/configs/uboot/X.Y/CONFIG_FILE`

Of course, there can be any number of configuration files. `mktcb` relies on the hypothesis that Linux and U-Boot do not break version compatibility! That is, a configuration for a given version `X.Y` can be used, without any manual assistance build **any** `X.Y.z` version.

## LIBRARY/patches

It may be necessary to apply patches to the TCB. There are the two same directories as for `LIBRARY/configs/`, however, directories with `X.Y.Z` are also tolerated. If such directories exist, their contents are scanned. If regular files are found, they are applied as patches on top of the sources. Note that the *ordering* is not specified, and you must not rely on dependencies between patches. 

For example, imagine we want to apply a patch on the Linux 5.4.0 (the initial release of the Linux 5.4) and one on the Linux 5.4.3 sources. The following file hierarchy must exist:

```
LIBRARY/patches/
└── linux
    ├── 5.4
    │   └── a.patch
    └── 5.4.3
        └── b.patch
```

Please note that the initial Linux release is **not** `5.4.0`, but `5.4`.


## LIBRARY/targets

This directory must contain [TOML][3] files that describe the configuration of the TCB to be built for "something". This "something" is called a *target*, that's just a textual identifier. Note that these files must end with the `.toml` extension.
For more details on how to write these files, refer to the [[Configuration Reference|Configuration-Reference]].


## LIBRARY/toolchains

`mktcb` performs cross-compilation. Target files state which toolchain should be used. This directory contain
[TOML][3] files that describe how the toolchain must be retrieved and how it is expected to work.
Note that these files must end with the `.toml` extension.
For more details on how to write these files, refer to the [[Configuration Reference|Configuration-Reference]].

[1]: https://www.denx.de/wiki/U-Boot
[2]: https://www.kernel.org/
[3]: https://github.com/toml-lang/toml