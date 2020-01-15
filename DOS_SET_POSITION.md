# DOS SET POSITION
0136h (310)

Set the file pointer.

Does not access the disk.

Does not check (or care) if pointer is >= 8 megabytes.

## ENTRY CONDITIONS
	B = File numbers
	E HL = File pointer 000000h...FFFFFFh (0...16777215)
	(E holds most significant byte; L holds leat
	significant byte)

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