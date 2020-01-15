# DD SEL FORMAT
0178h (376)

Initialise an XDPB for a standard format.

This routine does not affect or consider the freeze flag.

## ENTRY CONDITIONS
	A = Disk type
		0 = Spectrum +3 format (AMSTRAD PCW range - DD SS ST)
		1 = AMSTRAD CPC range system format
		2 = AMSTRAD CPC range data-only format
		3 = AMSTRAD PCW range - DD SS DT
		(other values = error)
	IX = Address of XDPB

## EXIT CONDITIONS
	If OK:
		Carry true
		A = Disk type
		DE = Size of 2 bit allocation vector
		HL = Size of hash table
	Otherwise:
		Carry false
		A = Error code
		DE HL corrupt
	Always:
		BC IX corrupt
		All other registers preserved
