The OFI build is the easiest and most portable way to build SOS for Cray XC systems.  The following dependencies are required:

 * [OFI libfabric](https://github.com/ofiwg/libfabric)

### Building and installing libfabric

Follow the directions (esp. for NERSC cori/edison systems) at [OFI libfabric-cray](https://github.com/ofi-cray/libfabric-cray/wiki/GNI-provider-building-it)
for building libfabric with the GNI provider activated.

### Building Sandia OpenSHMEM to use the libfabric GNI provider

First, make sure you have the Cray provided PrgEnv-gnu module loaded.  The GNI provider requires C11 atomics and the Intel compilers (at least up to 18.0.0.128) doesn't support them.  

Use the following configure options to build SOS to use the libfabric GNI provider, with Cray XPMEM and Cray PMI:

```
$ ./autogen.sh
$ ./configure --prefix=$HOME/sos --with-ofi=libfabric_install_dir --disable-fortran --disable-mr-scalable --with-pmi=/opt/cray/pmi/default --with-xpmem=/opt/cray/xpmem/default --enable-threads --enable-completion-polling
$ make
$ make install
```
If you prefer not to use XPMEM for on-node communication, you must enable hard polling, as shown below:
```
$ ./configure --prefix=$HOME/sos --with-ofi=libfabric_install_dir --disable-fortran --disable-mr-scalable --with-pmi=/opt/cray/pmi/default --enable-hard-polling --enable-threads --enable-completion-polling
```
Note that owing to a feature of Cray PMI, you will need to set the following environment variable before running OpenSHMEM jobs:
```
export PMI_MAX_KVS_ENTRIES=10000000
```
Note the maximum number of kvs entries may need to be increased depending on your job size.

On the NERSC Cori system, one can optionally used SLURM PMI.  In which case, use the following PMI related configure
options when configuring SOS:
```
--with-pmi --with-pmi-libdir=/usr/lib64/slurmpmi --enable-pmi1
```

For some reason SLURM PMI libraries are in a different location on the NERSC edison system.  If you wish to use the edison system, use the following PMI relate configure options when configure SOS:
```
--with-pmi=/opt/slurm/default --with-pmi-libdir=/opt/slurm/default/lib64/slurmpmi --enable-pmi1
```

If you get an error like this when the libsma is being linked:

```
CC       runtime-pmi2.lo
CCLD     libsma.la
ld: cannot find -lalpsutil
ld: cannot find -lalpslli
ld: cannot find -lugni
Makefile:577: recipe for target 'libsma.la' failed
make[2]: *** [libsma.la] Error 1
```
this likely means that your libfabric needs to be rebuilt.  This can happen after an OS upgrade on the system.  Cray software installed in /opt/cray/... is sometimes de-installed during such upgrades, resulting in the libfabric.la file having out-of-date linking information for libtool.

Note if your Cray XC system is running SLURM, you may be able to substitute 

```
--with-pmi=/opt/slurm/default  --enable-pmi1
``` 

if SLURM PMI was installed in the default location.  This is not the case for the NERSC cori system. 

**SPECIAL NOTE FOR NERSC USERS AS OF 8/8/17**
It appears that the Cray PE group has elected to move the install location of Cray PMI.  Probably
this is associated with some arbitrary release of the Cray PE software (different from the Cray
OS released software).  So, the above configure options need to be slightly modified:
```
--with-pmi=/opt/cray/pe/pmi/default
```
should be used in place of ```/opt/cray/pmi/default```.

### Woes of not using RPATH (OBSOLETE - THIS PROBLEM IS FIXED IN 1.3.2 and newer releases of SOS)

The SOS doesn't do a good job of rpathing shared libraries and binaries (including make check tests) at the time of this writing. That means you will likely need to adjust your LD_LIBRARY_PATH to pick up the right libfabric.so and the right libpmi.so.  This is left as an exercise to the reader.

### Testing the build

To test your build on a Cray XC system using SLURM, use the following ```$ make check``` command line:

```
make check TEST_RUNNER="srun -n 2 -C haswell --exclusive"
```
If you Cray XC system is using aprun, use
```
make check TEST_RUNNER="aprun -n 2"
```

### Compiling and running OpenSHMEM programs

The SOS build should be added to your path.  If you used the build instructions posted here, this is done by running the following command:

```
$ export PATH=$HOME/sos/bin:$PATH
```

Once SOS is in your path, you can use the compiler wrapper ```oshcc``` to compile your application and the launcher wrapper ```oshrun``` to run it.

Additionally you can utilize SMA_SYMMETRIC_HEAP_USE_HUGE_PAGES when applicable 

There is a gotcha if you had to use the Cray PMI, i.e. you used ```--with-pmi=/opt/cray/pmi/default``` when building SOS.  You have to set the following  environment variable in your ```.bashrc``` file or equivalent for your favorite shell:

```
export PMI_MAX_KVS_ENTRIES=1000000
```

Note if you are running really large jobs (> 1024 nodes), you may need to set ```PMI_MAX_KVS_ENTRIES``` higher.


Regardless of which PMI you used when configuring SOS, as of this writing, you will need to add the following to your ```.bashrc``` file or equivalent
for your favorite shell:

```
export SMA_OFI_ATOMIC_CHECKS_WARN=1
```

