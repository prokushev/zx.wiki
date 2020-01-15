# DD CHECK SECTOR
0169h (361)

Check a sector. (Uses the uPD765A scan equal command.)

Checks that the sector on disk is the same as the copy in memory.

Note that FFh (255) on disk or in memory always matches anything (see
uPD765A specification for further details).

## ENTRY CONDITIONS
	B = Page for C000h (49152)...FFFFh (65535)
	C = Unit (0/1)
	D = Logical track, 0 base
	E = Logical sector, 0 base
	HL = Address of copy of sector
	IX = Address of XDPB

## EXIT CONDITIONS
	If OK (equal):
		Carry true
		Zero true
		A corrupt
	If OK (not equal):
		Carry true
		Zero false
		A corrupt
	Otherwise:
		Carry false
		A = Error code
	Always:
		BC DE HL IX corrupt
		All other registers preserved