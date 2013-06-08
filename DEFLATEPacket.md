### DEFLATEPacket mixed protocol encapsulation for Minecraft: Pocket Edition

This protocol aims to use less bandwidth sending big packets / chunks of smaller packets compressed using DEFLATE.
It works encapsulating raw packets into this protocol, without modifying them. It follows a mixed approach, letting normal packets work and handling compressed packet seamlessly. Both parties must support this protocol, so a Handshake system exists.

__All numbers are Big-endian__

#### Packet Structure

| Packet ID | Field Name | Type | Notes |
| :---: | :--- | :--- | :--- |
| __0x99__ | Action | ubyte | 0 start, 1 stop, 2 send, 3 ACK |
| | Message ID | ushort | sent if _Action_ >= 2 |
| | Message Index | ushort | starting from 0, sent if _Action_ >= 2 |
| | Message Count | ushort | sent if _Action_ == 2 |
| | Data Length | ushort | sent if _Action_ == 2 |
| | Data | byte array | __DEFLATE Data__, sent if _Action_ == 2 |

#### Handshake
The handshake is needed so servers and proxies are able to know if the other party supports the _DEFLATEPacket_. The handsake will be sent by the connecting party, the proxy or client. The packet can be sent anytime.
* C = client / proxy
* S = Server

1. `[C-->S] DEFLATEPacket (Action = 0)`
2. Wait for `[S-->C] DEFLATEPacket (Action = 0)`
 * If not received, the server does not support DEFLATEPacket, then stop
3. `[S-->C] DEFLATEPacket (Action = 0)`
4. Handshake completed


#### Stop
The server or the proxy/client can stop DEFLATEPacket support anytime.

1. `[C<-->S] DEFLATEPacket (Action = 1)`
2. After that, the party replies with `DEFLATEPacket (Action = 1)`
3. DEFLATEPacket support finished. You can start again using the handshake anytime


#### Receiving/sending packets
Each data packet sent contains 3 additional fields, the _Message ID_, _Message Count_ and _Message Index_. These fields are used to reorder the packet, notify receival and request lost packets.

Each time you receive a _DEFLATEPacket_ with data (Action = 2), you've to reply with one that has Action = 3, the same Message ID and the same Message Index. If you don't receive that packet, the other party will resend it.

If you receive a packet that has been received, you can drop it. Keep in mind that the Message ID is a short, so it can rotate when the short space is filled.

#### Reordering packets
* After the specified number of packets have been received for a given Message ID, they have to bereordered and joined. The packet with the lower Message Index will be the first, then the next one...
* Then, you join all the data and INFLATE it (raw DEFLATE). Then, parse it following the _DEFLATE Data_ structure, and send packets back to the party / handle them. You don't have to worry about lost packets, they will be handled seamlessly using the normal protocol.

#### DEFLATE Data structure
__Max length 524280__

* Length short: (if length == 0xFFFF, stop)
* __sent if length != 0xFFFF:__
 * RAW Raknet Packet