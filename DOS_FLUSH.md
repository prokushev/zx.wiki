# DOS FLUSH
0142h (322)

Write any pending headers, data, directory entries for this drive.

This routine ensures that the disk is up to date. It can be called at
any time, even when files are open.

## ENTRY CONDITIONS
	A = Drive, ASCII 'A'...'P'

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