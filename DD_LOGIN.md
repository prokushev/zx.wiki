# DD LOGIN
0175h (373)

Log in a new disk.

Initialise the XDPB.

This routine does not affect or consider the freeze flag.

## ENTRY CONDITIONS
	C = Unit (0/1)
	IX = Address of destination XDPB

## EXIT CONDITIONS
	If OK:
		Carry true
		A = Disk type
		DE = Size of allocation vector
		HL = Size of hash table
	Otherwise:
		Carry false
		A = Error code
		DE HL corrupt
	Always:
		BC IX corrupt
		All other registers preserved
