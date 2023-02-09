This section provides documentation for developers and those interested in the workings of the Sandia OpenSHMEM code.

## Overall Software Design

SOS is comprised of several software layers:

1. Generic language bindings (C11/C++)
1. Language bindings (C/Fortran)
1. Internal, transport-independent API (shmem_internal_*)
1. Shared memory transport (XPMEM, CMA, memcpy)
1. Networking transport (Portals, OFI)

Aggressive inlining is used to reduce code path lengths for critical path operations.  Most operations collapse into a single SOS function call.  The OFI library also supports a direct mode, where provider code is inlined into SOS, further reducing code path lengths when that transport is used.  Code that implements the generic language bindings in inlined into the application and collapsed at compile time into a C routine invocation.

## Language Bindings Generation

The language bindings (C, C11, C++, and Fortran) are generated using a combination of tools:
1. Autoconf substitution (files ending with _.in_)
2. m4 macros (files endings with _4_, e.g. _c4_ or _h4_)
3. C preprocessor

Autoconf substitution is used for simple substitution of values that are gathered/detected during configuration (e.g. sizes of pSync arrays, support for compiler features, etc.).  Autoconf takes a file ending with _.in_ and produces the same file with the _.in_ removed from the filename.

Most of the generation work is done by m4.

## Defining Environment Variables

Environment variables should be added to the ```src/shmem_env_defs.h``` file.  Entries have the format:
```
SOS_ENV( name, kind, default, category, short description )
```
For example:
```
SHMEM_INTERNAL_ENV_DEF(INFO, bool, false, SHMEM_INTERNAL_ENV_CAT_OPENSHMEM,
                       "Print library information message at startup")
```
Info about the arguments:
* _name_ - The name of the environment variable (e.g. SHMEM_INFO name is INFO)
* _kind_ - The type of the variable (currently long, size, bool, or string)
* _default_ - The default value
* _category_ - The category, used for organizing the variables when printed (currently ```SHMEM_INTERNAL_ENV_CAT_OPENSHMEM```, ```SHMEM_INTERNAL_ENV_CAT_COLLECTIVES```, ```SHMEM_INTERNAL_ENV_CAT_TRANSPORT```, ```SHMEM_INTERNAL_ENV_CAT_INTRANODE```, ```SHMEM_INTERNAL_ENV_CAT_OTHER```)
* _short description_ - A string with a brief description of the variable (printed at startup when info is enabled)

Within the SOS code, the value of the environment variable can be retrieved through the corresponding ```name``` field that is automatically added to the ```shmem_internal_params`` structure, e.g., ```shmem_internal_params.INFO```.

The environment variable management code is implemented using the C preprocessor.  We first define the ```SHMEM_INTERNAL_ENV_DEF``` macro, next include the ```shmem_env_defs.h``` header, and then undefine the macro.  And voila, a whole bunch of code is generated.

For details on kinds and categories, refer to ```src/shmem_env.h```.  Defining new kinds involves defining the C type, printf format, and parsing routines.  Defining new categories will require updating code that traverses the params by category (e.g. ```shmem_internal_print_env```).

## Copyright Notices for New Contributions

When new development work requires a copyright notice, please include the notice as a comment at the top of all files that include the copyrighted material.  Additionally, please include the notice towards the top of the LICENSE file.  SOS is provided by a BSD style licenses, and other licenses (such as GPL or other copyleft variants) may not be approved due to legal complications.

## Developer instructions for renaming "master" branch to "main"
On Feb 8, 2023, SOS renamed the default git branch from "master" to "main". Developers can update their local repositories accordingly with these commands (for the `origin` remote):
```
git branch -m master main
git fetch origin
git branch -u origin/main main
git remote set-head origin -a
```
Affected developers may also want to rename the "master" branch on their downstream forks of SOS to "main" within the branch settings.