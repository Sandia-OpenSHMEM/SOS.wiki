## The Omni-Path Express (OPX) Provider for libfabric
OPX is a new Libfabric provider for Intel&reg; Omni-Path 100 HPC fabrics.  More information is provided here:
https://www.mpich.org/static/docs/slides/2021-sc-bof/Cornelis.pdf

## Building OFI libfabric:

Please use the `opx` provider of [OFI libfabric](https://github.com/ofiwg/libfabric).  Please use the `cornelisnetworks` [fork of libfabric](https://github.com/cornelisnetworks/libfabric/tree/main).

Libfabric may be setup to use the `opx` provider via the following configuration (tested with commit [13b3fc3f](https://github.com/cornelisnetworks/libfabric/commit/13b3fc3f009690c2c0057d5f08694ce6d80fa2df) on branch `main`):

```
$ ./configure --prefix=<libfabric_install_dir> --enable-opx --disable-sockets --disable-verbs --disable-usnic --disable-udp --disable-rxm --disable-rxd --disable-psm2
```

where <libfabric_install_dir> is an appropriate installation path (the `--disable-*` flags are optional, but may help to assure SOS chooses the `opx` provider).

### Building SOS to use the libfabric OPX provider

Use the following configure options to build SOS to use the libfabric OPX provider (with `--enable-thread-completion` and `--enable-manual-progress`):
```
$ ./autogen.sh
$ ./configure --prefix=<SOS_install_dir> --with-ofi=<libfabric_install_dir> --enable-pmi-simple --enable-thread-completion --enable-av-map=yes --enable-completion-polling --enable-hard-polling
$ make
$ make install
```
where `<SOS_install_dir>` is an appropriate installation path.