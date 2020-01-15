# DOS BYTE WRITE
011Bh (283)

Write a byte to a file.

Advance the file pointer.

## ENTRY CONDITIONS
	B = File number
	C = Byte to write

## EXIT CONDITIONS
	If OK:
		Carry true
		A corrupt
	Otherwise:
		Carry false
		A = Error code
	Always:
		BC DE HL IX corrupt
		All otehr registers preserved