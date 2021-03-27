The RF remote resides at I2C address 0x18 and is polled by the main board. Without an RF remote (or something emulating it), you'll only see NACKed attempts to write to 0x18 (as well as other unknown I2C addresses).

## RF remote operation

The stock RF remote is a fairly simple device. It contains 3 buttons (Mode, Plus, and Minus) and an LCD display. The Mode button is used to cycle through features, and Plus and Minus are used to turn on/off jets, adjust temperature, enter submenus, etc. The smarts for navigating the menus and determining what to put on the LCD display are actually in the main board of the hot tub. So to automatically monitor and control the hot tub, we end up emulating the various button presses of the remote and decoding would be on the LCD display.

## Generic transaction format

Communication to the remote is through a series of transactions. Each transaction consists of an I2C write to 0x18 followed by an I2C read from 0x18, and a transaction itself can be categorized as 'read' or 'write' depending on whether data is being sent to the remote or received from the remote. This is similar to most I2C devices where a write is done to set a register address (plus possibly data) and a read is done possibly to get data (and also acknowledge the transaction).

### Read transaction

Exactly 3 bytes sent from board: `00 <addr> <len>`<br>
Expected response: `<ack> <bytes> <checksum>`<br>
Where:
 - `<addr>` is 'register address' of read transaction (not to be confused with the I2C address, which is always 0x18)
 - `<len>` expected number of bytes to read back, always equal to 1 for the remote
 - `<ack>` acknowledge byte, depends on specific transaction and response
 - `<bytes>` bytes returned (always a single byte for remote)
 - `<checksum>` bitwise xor of `<ack>` and `<bytes>`

### Write transaction

More than 3 bytes sent from board: `00 <addr> <len> <bytes> <checksum>`<br>
Response: `<ack> <ack>`<br>
Where:
 - `<addr>` is 'register address' of write transaction (not the I2C address)
 - `<len>` number of bytes to write (unlike read, can be more than 1 byte)
 - `<bytes>` the bytes to write
 - `<checksum>` bitwise xor of all other bytes with 0x30
 - `<ack>` acknowledge byte, repeated, value depends on transaction

## Specific transaction types

Here are the specific transactions the main board makes with the RF remote. They are abbreviated as

`w <I2C bytes written...> r <I2C bytes read...>`

where the sequence of bytes written and read back follows the generic read or write transaction format above.

### Power-on sync (write)

The first time the main board sees that someone is listening on 0x18, it will send this write transaction and will expect ack bytes of 0x81. If you send the wrong ack bytes back, the control display on my hot tub says "Sync" and will become unresponsive as far as I can tell.

- `w 00 2a 01 90 8b r 81 81`

### Poll for button press (read)

After a successful power-on sync, the main board will query the remote once every polling loop (every 80ms on my tub). Respond with data and ack of 0x01 to indicate no button press, 0x19 to indicate that a button press event is pending, or 0x09 to get a status update without sending a button press event.

- `w 00 2a 01 r 01 01 00` - no button press
- `w 00 2a 01 r 19 19 00` - button was pressed!
- `w 00 2a 01 r 09 09 00` - get current status

Important! Once you do a power-on sync, you must respond to every poll request, even when you're not actively controlling anything. If you miss transactions for several seconds (maybe 10+ seconds), the hot tub will go into an error mode and you'll have to power-cycle it.

### Get button press event (read)

If you indicate a button was pressed (0x19 response to the button poll), then the main board will follow up with another read request to determine which button was pressed. Generic format:

- `w 00 34 01 r 19 <code> <checksum>`

The ack byte is always 0x19. `<code>` is a code representing one of the 3 buttons: 0x08 for Mode, 0x04 for Plus, 0x02 for Minus. Setting the msb of these button codes might represent a long press, but appears to have the same effect as a regular press on my tub.

- `w 00 34 01 r 19 08 11` - Mode button was pressed
- `w 00 34 01 r 19 04 1d` - Plus button was pressed
- `w 00 34 01 r 19 02 1b` - Minus button was pressed

### Display update (write)

After any button press or status update, the main board will do a display update transaction to tell the remote what to put on its LCD display. This consists of a 5-bit ASCII string plus some other bits for lighting up other indicators. The format is

- `w 00 2b 09 S0 S1 S2 S3 S4 T0 T1 T2 T3 <checksum> r 19 19`

where:
 - `S0` through `S4` is the string that's displayed. This could be a temperature, such as ` 101F` (hex: `20 31 30 31 46`) or a feature like `JET1 `. Pressing the Mode button will cycle through what's displayed.
 - `T0` through `T3` contain various status bits to light up different indicators in the remote. On my tub, it looks like `T2` and `T3` aren't used and are always 0. What I've decoded on my tub:
    - When `(T0 & 0x03 == 0x03)` temperature displayed is the set temperature.
    - When `(T0 & 0x03 == 0x01)` temperature displayed is the current temperature.
    - `T0 & 0x04` is the Jets icon.
    - `T0 & 0x08` is the Light icon.
    - `T0 & 0x40` is the Lock icon.
    - `T1 & 0x40` is the Summer Mode icon.
 - One caveat: Just because an icon is lit up doesn't mean that feature is on. For example, when you are in a Jet menu, the Jets icon will be on regardless of whether the jets are running.
 - The `<ack>` bytes are always 0x19.

### Mystery transaction (write)

After the display transaction, there's one more unknown write transaction:

- `w 00 00 01 50 61 r 01 01`

It's always a single-byte write of 0x50 on my tub and can be acked with 0x01 bytes. Maybe it's a firmware version of something?

## Code

See [tubComm.cpp](https://github.com/andrewwalters/smarttub/blob/master/NanoTubAt/src/tubComm.cpp) for an example of how to use this protocol to cycle through the remote control menus to control your hot tub.


