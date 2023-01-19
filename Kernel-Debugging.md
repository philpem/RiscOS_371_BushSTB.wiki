# Kernel debugging

## Module load debugging

Edit `Sources/OS_Core/Kernel/s/GetAll`. There are two definitions which enable module load/init debugging:

* `DebugROMInit`: Prints the name of each module as it's initialised.
* `DebugROMErrors`: Prints the name of any module which fails to initialise.

These can be enabled by changing `FALSE` to `TRUE`.