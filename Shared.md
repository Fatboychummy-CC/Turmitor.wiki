# Shared Data

This page contains information that is shared between the client and server
sides of Turmitor.

## Channel Information

The client and server communicate with each other using a wired modem network,
of which certain channels are specified for certain types of communication.

All of this data is contained in `TurmitorChannels.lua`, which is loaded by both
the client and server.

### Control Channels (11000-14999)

These channels are used for controlling the Turmitor array. The turtle array is
divided into chunks the size of a character (6x9 by default), and each chunk is
assigned a channel. For example, the turtles within character 1,1 will be
assigned channel 11000, and the turtles within character 1,2 will be assigned
channel 11001. Channels "wrap" at 51 characters wide (the size of a computer's
terminal by default), so character 2,1 will be assigned channel 11051. This
means there is a vertical limit of ~80 characters.

Do note that it is very unlikely that you will ever reach these limits, as the
amount of turtles will most likely crash your game before you reach the channel
limit.

Either side can get the channel used for a specific position by calling
`TurmitorChannels.get_client_channel(x, z)`. This function will return the
channel used for the specified position, just note that the position is
0-indexed instead (as it is mainly meant for internal use).

### "All" Channel (15000)

The "all" channel is used for sending commands to all turtles at once, such as
clearing the screen or resetting the turtles.

### Turtle Response Channel (10000)

This channel is used by the turtles to respond to commands sent by the server.

Currently, the only response implemented is the response to a `get_size`
command, in which the bottom-right turtle will respond with the size of the
array.

### Error Channel (10001)

This channel is used by the turtles to report errors to the server. This is
mainly useful for debugging purposes.

## Font Information

The default font used by Turmitor is ComputerCraft's own 6x9 font. This font is
stored in `data/font.fbmp`, and is currently only used by the client. The server
calculates offsets on its own from a few "magic numbers" for the size of the
font, and the client uses the font to calculate what block needs to be placed
given what the server sends.

Read more about the font format in the [Font](Font) page.

> [!WARNING]
> In the future, I will release a breaking change to the font format which will
> include character sizes, offsets, and the font itself in a single file. This
> will allow for more custom fonts to be used (and the font will thus be shared
> between the client and server, hence it being  here).

## Other Libraries Used

Turmitor uses the following extra libraries, all of which can be found in the
[Fatboychummy-CC/Libraries](https://github.com/Fatboychummy-CC/Libraries/) repo,
unless otherwise noted:

- `single_modem_network.lua`: Used to ensure that we only ever use one modem.
- `logging.lua`: A logging utility.
- `file_helper.lua`: A utility built around reading and writing files scoped to
  a directory.