The RF remote resides at I2C address 0x18 and is polled by the main board. Without an RF remote (or something emulating it), you'll only see NACKed attempts to write to 0x18 (as well as other unknown I2C addresses).

## Generic transaction format

Communication to the remote is through a series of transactions. Each transaction consists of an I2C write to 0x18 followed by an I2C read from 0x18, and a transaction itself can be categorized as 'read' or 'write' depending on whether data is being sent to the remote or received from the remote. This is similar to most I2C devices where a write is done to set a register address (plus possibly data) and a read is done possibly to get data (and also acknowledge the transaction).

### Read transaction

Exactly 3 bytes sent from board: `00 <addr> <len>`
Expected response: `<ack> <bytes> <checksum>`
Where:
 - `<addr>` is 'register address' of read transaction (not to be confused with the I2C address, which is always 0x18)
 - `<len>` expected number of bytes to read back, always equal to 1 for the remote
 - `<ack>` acknowledge byte, depends on specific transaction and response
 - `<bytes>` bytes returned (always a single byte for remote)
 - `<checksum>` bitwise xor of `<ack>` and `<bytes>`

### Write transaction

More than 3 bytes sent from board: `00 <addr> <len> <bytes> <checksum>`
Response: `<ack> <ack>`
Where:
 - `<addr>` is 'register address' of write transaction (not the I2C address)
 - `<len>` number of bytes to write (unlike read, can be more than 1 byte)
 - `<bytes>` the bytes to write
 - `<checksum>` bitwise xor of all other bytes with 0x30
 - `<ack>` acknowledge byte, repeated, value depends on transaction

