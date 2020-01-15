# DOS FREE SPACE
0121h (289)

How much free space is there on this drive?

## ENTRY CONDITIONS
	A = Drive, ASCII 'A'...'P'

## EXIT CONDITIONS
	If OK:
		Carry true
		A corrupt
		HL = Free space (in kilobytes)
	Otherwise:
		Carry false
		A = Error code
		HL corrupt
	Always:
		BC DE IX corrupt
		All other registers preserved
