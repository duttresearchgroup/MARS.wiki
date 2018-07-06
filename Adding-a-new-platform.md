Each new platform needs to define the following :
## perf_sense.c

## _common.h
Helper functions specific to platform
ex: core mapping (how the kernel maps the core to an index)

## defs.h
The following are defined
* Number of CPU cores
* Maximum number of perf counters than can be sampled concurrently
* Maximum number of sensing windows
* Minimum length of sensing window

## linux_sensing_setup

## linux_setup_info
We need to implement the pal_sys_info() function which returns a pointer to a sys_info_t object.
sys_info_t describes the architecture. sys_info_t has the following:
* Pointer to a list of core info
* Frequency domain (DVFS domains)
* Power domain (which core is sensed by which power sensor)

