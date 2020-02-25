# DD L XDPB
0187h (391)
Initialise an XDPB for a given format.

This routine does not affect or consider the freeze flag.

## ENTRY CONDITIONS
	IX = Address of destination XDPB
	HL = Address of source [[disk specification]]

## EXIT CONDITIONS
	If OK:
		Carry true
		A = Disk type recorded on disk
		DE = Size of allocation vector
		HL = Size of hash table
	If bad format:
		Carry false
		A = Error code
		DE HL corrupt
	Always:
		BC IX corrupt
		All other registers preserved

