# DOS GET EOF
0139h (313)

Get the end of file (EOF) file position greater than all written byte
positions.

Does not affect the file pointer.

Does not consider soft-EOF.

## ENTRY CONDITIONS
	B = File number

## EXIT CONDTITIONS
	If OK:
		Carry true
		A corrupt
		E HL = File pointer 000000h...FFFFFFh (0...16777215)
		(E holds most significant byte; L holds leat
		significant byte)
	Otherwise:
		Carry false
		A = Error code
		E HL Corrupt
	Always:
		BC D IX corrupt
		All other registers preserved