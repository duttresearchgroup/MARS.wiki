deamonizer.cc is responsible for setting up a daemon.
The call to the daemonize() forks a child process which performs the remaining tasks, while exiting the parent process. This also redirects output to the kernel ring buffer. 

daemon_run_sys() will call the start() of the System which we pass in the parameter. 