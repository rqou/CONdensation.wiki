Cirque Pinnacle AFE in raw mode

```
r0x00                           Firmware ASIC ID
    always 0x07

r0x01                           Firmware revision number
    always 0x3A

r0x02                           Status
    bit 3   Command Complete
    bit 2   Data Ready

r0x03                           Main Control
    bit 4   Raw mode sampling enabled
    bit 3   Raw mode enable
    bit 2   Sleep Enable
    bit 1   Shutdown
    bit 0   Reset

r0x04                           ???

r0x05                           ???
    bits 7,6    ADC attenuation

r0x06                           ???

r0x07                           ???

r0x08                           ???

r0x09                           ???

r0x0A, r0x0B                    Polling pattern start address

r0x0C                           ???

r0x0D                           ???

r0x0E                           Polling control register
    bits ?-0    Poll count

r0x0F                           ???

r0x10                           ???

r0x11, r0x12                    Polling result register

r0x13, r0x14, r0x15, r0x16      Available for use?
    used to store mask value for initial polling

r0x17, r0x18, r0x19, r0x1A      Available for use?
    used to store pattern value for initial polling

r0x1B                           Extended register value
r0x1C, r0x1D                    Extended register address
r0x1E                           Extended register control
    bit 3   Write autoincrement
    bit 2   Read autoincrement
    bit 1   Write
    bit 0   Read

r[0xd8, 0xd9]                   ???
```