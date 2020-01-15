# DD READ ID
016Fh (367)

Read a sector identifier.

## ENTRY CONDITIONS
	C = Unit (0/1)
	D = Logical track, 0 base
	IX = Address of XDPB

## EXIT CONDITIONS
	If OK:
		Carry true
		A = Sector number from identifier
	Otherwise:
		Carry false
		A = Error code
	Always:
		HL = Address of result buffer in page 7
		BC DE IX corrupt
		All other registers preserved

