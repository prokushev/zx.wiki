# DOS GET POSITION
0133h (307)

Get the file pointer.

## ENTRY CONDITIONS
	B = File number

## EXIT CONDITIONS
	If OK:
		Carry true
		A corrupt
		E HL = File pointer 000000h...FFFFFFh (0...16777215)
		(E holds most significant byte; L holds leat
		significant byte)
	Otherwise:
		Carry false
		A = Error code
		E HL corrupt
	Always:
		BC D IX corrupt
		All other registers preserved