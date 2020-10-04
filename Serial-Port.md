Serial port was designed to support remotes, docks and other external devices, thanks to 3.3V output, easily accessible data lines and custom serial protocol called [Apple Accessory Protocol (AAP)](https://github.com/NekoMod/iPod-Wiki/wiki/Apple-Accessory-Protocol). It enables external devices to control nearly all aspects of music playback and some general settings.

## Support
Serial port was introduced in 3rd generation iPod in a from of a 4-pin remote connector next to the audio jack. With 5th generation and removal of remote connector, serial port has been moved to 30-pin dock connector. Serial port in a form of a dock connector is believed to be supported by all later model iPods (and iPhones) all the way up to iPod Touch 3rd gen and iPhone 3GS<sup>1</sup>. It is unclear whether or not previous iPod generations (4th and 3rd) had serial port in their dock connectors. 1st and 2nd generation iPods hardware supports serial port, but it is not easily accessible.

| Model                       | Connector     | Features supported      |
|-----------------------------|---------------|-------------------------|
| 1st & 2nd gen               | -             | -                       |
| 3rd gen                     | Remote        | Remote, voice recording |
| 4th gen                     | Remote & Dock | Remote, voice recording |
| >=5th gen                   | Dock          | Remote, voice recording |
| Nano 1st gen                | Dock          | Remote                  |
| >=Touch 1st gen             | Dock          | Remote                  |
| >=Touch 3rd gen<sup>1</sup> | Dock          | Remote (only mode 2)    |

Serial port support varies in different iPod operating systems:
* Stock firmware - full AAP support.
* Rockbox - partial AAP support, plugins have direct access to serial port functions and raw data.
* iPodLinux - Podzilla partially supports AAP, shell has direct access to serial port at `/dev/ttyS0` with raw data.

## General info
Serial port uses standard 8N1 serial protocol with speed of 19200 baud. Higher speeds of up to 57600 baud are supported, but 38400 baud is the highest safe value (in terms of data integrity).

iPod serial works in 3.3V logic, so in order to safely connect it to other devices, voltage dividers or logic level converters are advised.

## Remote connector
TODO: describe how to and stuff

## Dock connector
Playing around with serial port through dock connector is much harder than it is with remote connector. It not only requires male connector with access to serial pins but also a correct resistor to force iPod into desired serial mode. Pins below are required for operation:

|Pin no|Role                           |
|------|-------------------------------|
|1     |Ground <sup>2</sup>            |
|12    |TX aka sending line            |
|13    |RX aka receiving line          |
|21    |Accessory indicator            |

A 500kΩ (±1kΩ) resistor between ground and accessory indicator pin forces iPod into serial port mode. Some sources claim that 6.8kΩ resistor does the same thing, but we were unable to replicate this.

## Trivia
* <sup>1</sup>On iPod Touch 3rd gen and iPhone 3G/3GS "This accessory is not made to work with iPhone" popup will be displayed when serial port is connected. It will also occasionally prompt user to enter Airplane Mode which is reported to completely shut down the device. AAP mode 2 commands work fine, although mode 4 commands do not.

* <sup>2</sup>Some sources claim that pin 11 is designed to be serial ground, but others claim that its purpose is audio switching. It's yet to be determined, but normal ground pin works fine.

* Apple iPod Remote was bundled with some 3rd gens - probably with these which also had dock included.

* It is possible that serial port is somehow responsible for SPDIF audio output from classic iPods. In docks having such a feature, USB is believed to transport audio data, but serial port is also used, even when no buttons or any other means of playback control are present on the dock. This needs further investigation.

## Bibliography
[Apple Accessory Protocol, supported devices and basic info](http://www.ipodlinux.org/Apple_Accessory_Protocol/) - iPodLinux Project, access 25.07.2020.

[Serial port usage under iPodLinux](http://www.ipodlinux.org/Remote.html) - iPodLinux Project, access 26.07.2020.

[General info about serial port in 3rd and 4th gen, building a connector](http://www.ipodlinux.org/Serial_Port/) - iPodLinux Project, access 26.07.2020.

[Basic info, custom remote connector, real world use](http://petertyser.com/motion-based-ipod-remote-control/) - Peter Tyser Blog, access 25.07.2020.

[Pinout, resistor values](https://pinouts.ru/PortableDevices/ipod_pinout.shtml) - Pinouts.ru, access 28.07.2020.

[Same as above](https://allpinouts.org/pinouts/connectors/portable_device/apple-ipod-ipad-and-iphone-dock/) - AllPinouts, access 28.07.2020.

[Voice recorders and remotes support](https://everymac.com/systems/apple/ipod/ipod-faq/ipod-voice-recorders-microphones-remote-controls.html) - EveryMac, access 06.08.2020.