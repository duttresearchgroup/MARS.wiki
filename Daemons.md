User level programs that we run after loading the kernel modules.

## Interface Test
interfacetest.cc is the daemon that serves as a basic test of our framework. 
It calls the following functions defined in Runtime / Daemon
1. daemon_setup
2. daemon_run_sys, takes InterfaceTest as parameter, which is a System instance.