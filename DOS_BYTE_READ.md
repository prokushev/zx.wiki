# DOS BYTE READ
0118h (280)

Read a byte from a file.

Advance the file pointer.

Tests for soft-EOF (1Ah (26)). As this condition is not latched, it is
possible to read past soft-EOF.

EOF is latched.

The caller must decide whether or not soft-EOF is of interest. This
would normally be the case only when reading an ASCII file.

Reading EOF will produce an error.

## ENTRY CONDITIONS
	B = File number

## EXIT CONDITIONS
	If OK - Byte <> 1Ah (26) (soft-EOF)
		Carry true
		Zero false
		A corrupt
		C = Byte
	If OK - Byte = 1Ah (26) (soft-EOF)
		Carry true
		Zero true
		A corrupt
		C = Byte
	Otherwise:
		Carry false
		A = Error code
		C corrupt
	Always:
		B DE HL IX corrupt
		All other registers preserved