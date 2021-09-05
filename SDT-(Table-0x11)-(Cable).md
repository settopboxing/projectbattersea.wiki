# Notes

_generic_descriptor tag="0xCA"_ relates to display of a channel in the EPG. It contains a variable number of bytes and appears to have a minimum length of 9 bytes. The format, at this point, is understood to be:

* 2 bytes: Channel number (eg: 0x00 0x64 = Channel 100)
* 1 byte: Channel name length (eg: "BBC One" is 7 bytes long, this byte would contain 0x07)
* N bytes: Channel name (ASCII encoded channel name of the length specified in the previous byte, eg: "BBC One", to be displayed on info panes and EPG mini TV)
* 1 byte: Channel genre (specifies the EPG category the channel belongs to, eg: Children's (0x05) or Music (0x08))
* 5 bytes: The purpose of these bytes is currently unknown

This appears to function only on Virgin firmware.