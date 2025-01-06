| Address | Length | Description |
| --- | --- | --- |
| $00-$FF | 256 Bytes | Zero Page |
| $0100-$01FF | 256 Bytes | Stack |
| $0200-$02FF | 256 Bytes | Registers |
| $0300-$03FF | 256 Bytes | Buffers and Variables |
| $0400-$08AF | 40x30=1200 Bytes | screenMem |


| Address | Length | Description |
| --- | --- | --- |
| $0300 | $20/32 Bytes | tmpReadWriteBuffer (Storage API) |
| $0320 | $20/32 Bytes | tmpCommandBuffer (Storage API) |
| $0340 | 1 Byte | curPosX (Screen API) |
| $0341 | 1 Byte | curPosY (Screen API) |
| $0342 | 1 Byte | cursorChar (Screen API) |
| $0343 | 1 Byte | inpBufLen (Input API) |
| $0344 | 1 Byte | inpBufCur (Input API) |