These are some experimental modules to play around with.

# Simple
## Simple - REALLY simple memory mapping demonstration.
The code comes code from the book "Linux Device Drivers" by Alessandro Rubini and Jonathan Corbet, published by O'Reilly & Associates.

Creates a sample device in /dev.

Steps to get it working:
1. Compile
2. Generate .ko
3. Run script simple_load to load the module. When done, run simple_unload

Note : _simple_open, _simple_release doesn't do anything since this is a dummy device.