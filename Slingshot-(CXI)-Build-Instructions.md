## Building and Installing Sandia OpenSHMEM (SOS) on HPE Slingshot Fabric:

If you have a libfabric version that includes CXI provider that can be used to configure and run SOS on HPE Slingshot network.

### Building SOS to use the libfabric CXI providers

Use the following configure options to build SOS to use the libfabric CXI provider:
```
$ ./autogen.sh
$ ./configure --prefix=<SOS_install_dir> --with-ofi=<libfabric_install_dir> --enable-pmi-simple --enable-ofi-mr=basic --enable-mr-endpoint --enable-ofi-manual-progress
$ make
$ make install
```

where `<SOS_install_dir>` is an appropriate installation path for SOS and `<libfabric_install_dir>` is the libfabric installation path with CXI provider enabled. The basic memory registration for OFI should be enabled via `--enable-ofi-mr=basic` flag. Also, `--enable-mr-endpoint` should be used to enable `MR-ENDPOINT` in OFI for memory registration. For this configuration, `--enable-ofi-manual-progress` needs to be used to enable `FI_MANUAL_PROGRESS` as data progress option. 


### Compiling and running OpenSHMEM programs

The SOS build should be added to your path.  If you have used the build instructions posted here, this is done by running the following command:

```
$ export PATH=<SOS_install_dir>/bin:$PATH
```

Once SOS is in your path, you can use the compiler wrapper `oshcc` to compile your application and the launcher wrapper `oshrun` to run it.  Please assure you have a compatible launcher, such as [Hydra 3.2 or newer](http://www.mpich.org/downloads/).

To run SOS programs over CXI, SOS can be instructed to use the provider by setting the following environment variable:
```
SHMEM_OFI_PROVIDER="cxi"
```

### Performance Tuning

XPMEM can be leveraged to route intranode PEs through a shared memory interface. This can be enabled with the configuration parameter `--with-xpmem` e.g. `--with-xpmem=/usr/lib`

Mapping PEs and NICs

Intranode PEs will automatically use the NICs that are located physically close to the CPU the PE is mapped to during start up. The OS scheduler may migrate PEs to other CPU cores if they are not pinned. It is critical to maximize locality and reduce cache misses.

Job launchers unfortunately have different ways of accomplishing this.
e.g MPICH supports the parameter `--cpu-bind`

For performance sensitive workloads you should use hwloc to examine the CPU socket/core to NIC mappings of the target host and develop a core list e.g. This system has two domains 1 with cores 0-63 and 2 with cores 64-127 with a NIC attached to each. An optimal pinning map for an 8 PE/node job would be `0,1,2,3,64,65,67,68` on MPICH this would be accomplished with the parameter: `--cpu-bind list:0:1:2:3:64:65:67:68`  

Please refer to the [Troubleshooting wiki page](https://github.com/Sandia-OpenSHMEM/SOS/wiki/Troubleshooting) if you encounter any issues.  If your particular problem is not covered in the wiki, please submit an issue through Github.
