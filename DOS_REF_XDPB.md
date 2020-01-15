# DOS REF XDPB
0151h (337)

Point at the XDPB for this drive. (The XDPB is required by the floppy
disk driver routines.)

## ENTRY CONDITIONS
	A = Drive, ASCII 'A'...'P'

## EXIT CONDITIONS
	If OK:
		Carry true
		A corrupt
		IX = Address of XDPB
	Otherwise:
		Carry false
		A = Error code
		IX corrupt
	Always:
		BC DE HL corrupt
		All other registers preserved