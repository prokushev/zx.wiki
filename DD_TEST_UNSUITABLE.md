# DD TEST UNSUITABLE
0172h (370)

Check that disk is suitable to write to.

A single track disk will not work in a double track drive, and vice
versa.

## ENTRY CONDITIONS
	C = Unit (0/1)
	IX = Address of XDPB

## EXIT CONDITIONS
	If suitable:
		Carry true
		A corrupt
	Otherwise:
		Carry false
		A = Error code
	Always:
		BC DE HL IX corrupt
		All other registers preserved