## Memory Map
BMON is to be inserted in the ROM socket on the TEC-1F.  The initial user starting address is `0x2000`
| **Address** | **Description** |
| ------- | ----------- |
| 0x0000 - 0x1FFF | BMON Monitor Read only |
| 0x2000 - 0x3EFF | User RAM |
| 0x3F00 - 0x3FFF | BMON Reserved RAM |
| 0x4000 - 0x5FFF | RAM Expansion Port (Add-On Slot) |
| 0x6000 - 0xFFFF | User Access via Memory Headers |

Between `0x3F00 - 0x3FFF` is a reserved area for BMON.  Some parts of this area can be modified by the user (see Main Features), but in general, it is advised not to modify.  There is free RAM Between `0x3FA0` and  `0x3FDF`.  This area is used by the BMON Expansion ROM.  The Stack is also in this area starting at `0x3F20`.
