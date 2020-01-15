# DD WRITE SECTOR
0166h (358)

Write a sector.

## ENTRY CONDITIONS
	B = Page for C000h (49152)...FFFFh (65535)
	C = Unit (0/1)
	D = Logical track, 0 base
	E = Logical sector, 0 base
	HL = Address of buffer
	IX = Address of XDPB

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