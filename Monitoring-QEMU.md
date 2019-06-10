QEMU includes a monitoring console to allow intraction with QEMU and the guest as they are running.  To invoke the monitor in standard mode, hold ```crtl-alt``` to escape the capture mode, and then press ```Shift-2``` and ```Shift-1``` to alternate between the guest and the monitor.

When QEMU is running, it provides a monitor console for interacting with QEMU. Through various commands, the monitor allows you to inspect the running guest OS, change removable media and USB devices, take screenshots and audio grabs, and control various aspects of the virtual machine.

Alternatively the monitor can be redirected to using the ```-monitor <dev>``` command line option.  Using ```-monitor stdio``` will send the monitor to the standard output, this is most useful when using qemu on the command line.

See [the documentation](https://en.wikibooks.org/wiki/QEMU/Monitor) for a complete list of commands.