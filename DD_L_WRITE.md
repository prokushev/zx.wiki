# DD L WRITE
0193h (403)

Low level uPD765A write command.

Write data.

Write deleted data.

Format a track.

Scan equal.

Scan low or equal.

Scan high or equal.

Parameter block format:

	Byte 0		- Page for C000h (49152)...FFFFh (65535)
	Bytes 1...2	- Address of buffer
	Bytes 3...4	- Number of bytes to transfer
	Byte 5		- Number of command bytes
	Bytes 6...	- Command bytes

Writes commands.

Writes data.

Reads results.

Motor must be running.

## ENTRY CONDITIONS
	HL = Address of parameter block

## EXIT CONDITIONS
		HL = Address of result buffer in page 7
	Always:
		AF BC DE IX corrupt
		All other registers preserved

