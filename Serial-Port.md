Serial port was designed to support remotes, docks and other external devices, thanks to 3.3V output, easily accessible data lines and custom serial protocol called Apple Accessory Protocol (AAP). It enables external devices to control nearly all aspects of music playback and some general settings.

### Support
Serial port was introduced in 3rd generation iPod in a from of a 4-pin remote connector next to the audio jack. With 5th generation and removal of remote connector, serial port has been moved to 30-pin dock connector. Serial port in a form of a dock connector is believed to be supported by all later model iPods (and iPhones) all the way up to iPod Touch 3rd gen and iPhone 3GS. It is unclear whether or not previous iPod generations (4th and 3rd) had serial port in their dock connectors. 1st and 2nd generation iPods hardware supports serial port, but it is not easily accessible.

| Model             | Connector |
|-------------------|-----------|
| 1st gen           | -         |
| 2nd gen           | -         |
| 3rd gen           | Remote    |
| 4th gen           | Remote    |
| 5th gen and later | Dock      |

Serial port support varies in different iPod operating systems:
* Stock firmware - full AAP support.
* Rockbox - partial AAP support, plugins have direct access to serial port functions and raw data.
* iPodLinux - Podzilla partially supports AAP, shell has direct access to serial port at `/dev/ttyS0` with raw data.

### General info
Serial port uses standard 8N1 serial protocol with speed of 19200 baud. Higher speeds of up to 57600 baud are supported, but 38400 baud is the highest safe value (in terms of data integrity).

iPod serial works in 3.3V logic, so in order to safely connect it to other devices, voltage dividers or logic level converters are advised.

### Remote connector
TODO: describe how to and stuff

### Dock connector
Playing around with serial port thru dock connector is much harder than it is with remote connector. It not only requires male connector with access to serial pins but also a correct resistor to force iPod into desired serial mode.

### Apple Accessory Protocol

### Trivia

### Bibliography
[Apple Accessory Protocol, supported devices and basic info](http://www.ipodlinux.org/Apple_Accessory_Protocol/) - iPodLinux Project, access 25.07.2020.

[Serial port usage under iPodLinux](http://www.ipodlinux.org/Remote.html) - iPodLinux Project, access 26.07.2020.

[General info about serial port in 3rd and 4th gen, building a connector](http://www.ipodlinux.org/Serial_Port/) - iPodLinux Project, access 26.07.2020.

[Basic info, custom remote connector, real world use](http://petertyser.com/motion-based-ipod-remote-control/) - Peter Tyser Blog, access 25.07.2020.

