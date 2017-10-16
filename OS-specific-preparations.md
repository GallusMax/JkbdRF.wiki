## Serial port config

The reader hardware comes as USB or ethernet device. Connecting an ethernet device is easy once you have figured out its IP. May your DHCP help you :-) 
In order to connect the USB it has to be recognized as USB serial by the OS.
### Linux 
Since 2016 the kernel accepts the Tagsys devices as serial devices. The device appears as /dev/ttyUSBn on attaching.

Using older kernels is possible with an appropriate modprobe.conf extension defining 0x403/0xf0e9 as serial device:

    # file /etc/modprobe.d/tagsys.conf
    #options ftdi_sio vendor=0x403 product=0xf0e9 debug
    options ftdi_sio vendor=0x403 product=0xf0e9


### OSX
(I have forgotten that, as it just works)

### DOS aka Windows
Bundled with the Reader comes the installation (CD). First you will have to install the serial "driver" and after that the Tagsys "driver". So two installations later the Reader may shine up in the Hardware Galley as COMx. Beware: after the next boot it may be COMy 
that will be connected 