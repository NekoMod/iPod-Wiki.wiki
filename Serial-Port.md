Serial port was introduced in 3rd generation iPod in a form of a 4-pin remote connector right next to the audio jack. It was designed to support external remotes, thanks to 3.3V output and custom serial protocol called Apple Accessory Protocol. With 5th generation and removal of remote connector, serial port has been moved to 30-pin dock connector. It is unclear whether or not previous generations had serial port in their dock connectors. 1st and 2nd generation iPods hardware supports serial port, but it is not easily accessible. Serial port in dock connector is believed to be supported by all later model iPods (and iPhones) all the way to iPod Touch 3rd gen and iPhone 3GS.

| Model             | Connector |
|-------------------|-----------|
| 1st gen           | -         |
| 2nd gen           | -         |
| 3rd gen           | Remote    |
| 4th gen           | Remote    |
| 5th gen and later | Dock      |

### General info
Serial port uses standard 8N1 serial protocol with speed of 19200 baud. Higher speeds of up to 57600 baud are supported, but 38400 baud is the highest safe value (in terms of data integrity).

iPod serial works in 3.3V logic, so in order to safely connect them to other devices, voltage dividers or logic level converters are advised.

### Remote connector
TODO: describe how to and stuff

### Dock connector
TODO: same as above

### Bibliography
[Apple Accessory Protocol, supported devices and basic info](http://www.ipodlinux.org/Apple_Accessory_Protocol/) - iPodLinux Project, access 25.07.2020.

[Basic info, custom remote connector, real world use](http://petertyser.com/motion-based-ipod-remote-control/) - Peter Tyser Blog, access 25.07.2020.

