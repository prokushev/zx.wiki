# DOS SET ACCESS
0145h (325)

Try to change the access mode of an open file.

This routine will fail if the file is already open, in an incompatible
access mode, or if write access is required for a read-only file or
disk.

## ENTRY CONDITIONS
	B = File number
	C = Access mode required
		Bits 0...2 values:
			1 = exclusive-read
			2 = exclusive-write
			3 = exclusive-read-write
			5 = shared-read
			(all other bit settings reserved)
		Bits 3...7 = 0 (reserved)

## EXIT CONDITIONS
	If OK:
		Carry true
		A corrupt
	Otherwise:
		Carry false
		A = Error code
	Always:
		BC DE HL IX corrupt
		All other registers preserved