| Address | Length | Description |
| --- | --- | --- |
| $0000-$00FF | 0,39% 256 Bytes | Zero Page |
| $0100-$01FF | 0,39% 256 Bytes | Stack |
| $0200-$02FF | 0,39% 256 Bytes | Registers |
| $0300-$03FF | 0,39% 256 Bytes | Buffers and Variables |
| $0400-$08AF | 1,83% 40x30=1.200 Bytes | Screen Memory |
| $08B0-$CFFF | 77,73% 199x256=51.024 Bytes | Free / Editor Cache |
| $D000-$FFFF | 18,75% 48x256=12.288 Bytes | Bios |


| Address | Length | Description |
| --- | --- | --- |

| $00 | 1 Bytes | lowByteZp |
| $01 | 1 Bytes | highByteZp |
| $F8-$F9 | 1 Word/2 Bytes | sourceAddr |
| $F6-$F7 | 1 Word/2 Bytes | editorCacheCursor |
| $F8-$F9 | 1 Word/2 Bytes | sourceAddr |
| $FA-$FB | 1 Word/2 Bytes | destinationAddr |
| $FC-$FD | 1 Word/2 Bytes | tmpPointer |
| $FE-$FF | 1 Word/2 Bytes | tmpCursor |



| Address | Length | Description |
| --- | --- | --- |
| $0300 | $20/32 Bytes | tmpReadWriteBuffer (Storage API) |
| $0320 | $20/32 Bytes | tmpCommandBuffer (Storage API) |
| $0340 | 1 Byte | curPosX (Screen API) |
| $0341 | 1 Byte | curPosY (Screen API) |
| $0342 | 1 Byte | cursorChar (Screen API) |
| $0343 | 1 Byte | inpBufLen (Input API) |
| $0344 | 1 Byte | inpBufCur (Input API) |