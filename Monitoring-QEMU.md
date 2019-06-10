# High-Level Commands via QMP
QEMU includes a monitoring console to allow interaction with QEMU and the guest as they are running via the QEMU Monitoring Protocol.  To invoke the monitor in standard mode, hold ```crtl-alt``` to escape the capture mode, and then press ```Shift-2``` and ```Shift-1``` to alternate between the guest and the monitor.

When QEMU is running, it provides a monitor console for interacting with QEMU. Through various commands, the monitor allows you to inspect the running guest OS, change removable media and USB devices, take screenshots and audio grabs, and control various aspects of the virtual machine.

The monitor can be redirected by using the ```-monitor <dev>``` command line option.  Using ```-monitor stdio``` will send the monitor to the standard output.  Alternately, the monitor can be run via a local socket as such: ```-qmp tcp:<address>:<port>,server,nowait```  This runs on a local IP address (e.g.localhost) and port so that a simple telnet or socket program can be used to interact with qemu.

See [the documentation](https://en.wikibooks.org/wiki/QEMU/Monitor) for a complete list of commands, listed here for convenience:
* netdev_add
* device_add
* query-qmp-schema
* xen-set-replication
* xen-set-global-dirty-log
* xen-save-devices-state
* xen-load-devices-state
* xen-colo-do-checkpoint
* x-debug-block-dirty-bitmap-sha256
* x-colo-lost-heartbeat
* x-blockdev-remove-medium
* x-blockdev-insert-medium
* x-blockdev-change
* watchdog-set-action
* transaction
* trace-event-set-state
* trace-event-get-state
* system_wakeup
* system_reset
* system_powerdown
* stop
* set_password
* set_link
* send-key
* screendump
* rtc-reset-reinjection
* ringbuf-write
* ringbuf-read
* remove-fd
* quit
* query-xen-replication-status
* query-vnc-servers
* query-vnc
* query-vm-generation-id
* query-version
* query-uuid
* query-tpm-types
* query-tpm-models
* query-tpm
* query-target
* query-status
* query-spice