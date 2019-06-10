# High-Level Commands via QMP
QEMU includes a monitoring console to allow interaction with QEMU and the guest as they are running via the QEMU Monitoring Protocol.  To invoke the monitor in standard mode, hold ```crtl-alt``` to escape the capture mode, and then press ```Shift-2``` and ```Shift-1``` to alternate between the guest and the monitor.

When QEMU is running, it provides a monitor console for interacting with QEMU. Through various commands, the monitor allows you to inspect the running guest OS, change removable media and USB devices, take screenshots and audio grabs, and control various aspects of the virtual machine.

The monitor can be redirected by using the ```-monitor <dev>``` command line option.  Using ```-monitor stdio``` will send the monitor to the standard output.  Alternately, the monitor can be run via a local socket as such: ```-qmp tcp:<address>:<port>,server,nowait```  This runs on a local IP address (e.g.localhost) and port so that a simple telnet or socket program can be used to interact with qemu.  A complete run would then be:

> `qemu-system-x86_64 -hda test.img -net nic -net user -cdrom ~/Downloads/alpine-virt-3.9.4-x86_64.iso -qmp tcp:localhost:4444,server,nowait`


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

# Low-Level Commands with GDB
GDB is kind of implemented as a stub, enough so that basic commands can be issued with GDB connected through a debug socket.  By issuing the ```-s``` flag when invoking qemu, a gdb socket will be established at localhost:1234.  Then, you can start GDB in a terminal and start exploring:
```
$> gdb
(gdb) set architecture i386:x86-64     //default is 32-bit, change for 64 bit guests
(gdb) target remote localhost:1234
```

Once GDB is running, you can issue the continue command, and then step through n instructions using ```si <n>```

![GDB Disassembly](https://github.com/SLongofono/QEMU-Adventures/blob/master/assets/images/gdbasm.png)

# Hacking Together a Single Tool
Since QMP can be run via python, and gdb includes all the functionality that QMP does not, why not smash them together and make a more comprehensive tool?
