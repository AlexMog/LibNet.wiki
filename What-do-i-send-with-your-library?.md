This is a good question. When you use the sending methods, your packet is going to be set with a header.

This header contains the total size of your packet (in a int64, so 8 bits).

For example, this is your packet, who is containing a String "I AM A PACKET"

|I| |A|M| |A| |P|A|C|K|E|T|

The library is going to add a header on your packet, who defines his size.

Your packet looks like this now:

The 8 first bits are used for the size:

|0|0|0|0|1|1|1|0|I| |A|M| |A| |P|A|C|K|E|T|

The numeric part is the size of our packet there.

When a packet is readed by the library, the datas readed are only the next datas to the first 8bits.

So you don't have to modify your packet to access datas :).

If you want to use your own methods, and you want to access your datas, let's take the example that the packet is on the address 0x00000000, you will need to access the address 0x00000008 to get the datas!

**WARNING: I'm talking about the Packet who is send, not the class Packet who is not the same thing!** This class is used to set datas in a packet.