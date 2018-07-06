Each new platform needs to define the following :
## perf_sense.c

## _common.h
Helper functions specific to platform
ex: core mapping (how the kernel maps the core to an index)

## defs.h
Defines number of CPUS, number of perf counters you can sample concurrently

## linux_sensing_setup

## linux_setup_info