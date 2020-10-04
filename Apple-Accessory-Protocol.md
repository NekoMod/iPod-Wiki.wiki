Apple Accessory Protocol (often called AAP) is a serial protocol used to communicate iPod with interactive external devices through [serial port](https://github.com/NekoMod/iPod-Wiki/wiki/Serial-Port). It consists of 4 modes:

|Code|Name                      |
|----|--------------------------|
|0x00|Mode select               |
|0x01|Voice Recorder            |
|0x02|Simple iPod Remote        |
|0x04|Advanced iPod Remote (AiR)|

All of which have slight differences and own subsets of commands. When serial cable gets connected, iPod defaults into mode select. 

### Mode select
Mode select enables switching into other, more useful modes.

TODO: how

### Voice Recorder (mode 1)

When switched to, iPod enters Voice Memo screen. Recording will start when "enter mode 1" command is sent again.

Requests:

-

Responses:

|Value    |Meaning                 |
|---------|------------------------|
|0x01 0x00|Recording started       |
|0x01 0x01|Recording stopped/paused|
