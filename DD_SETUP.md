# DD SETUP
015Dh (349)

Set up disk parameters.

Send a specify command.

Parameter block format:

	Byte 0 - Motor on time (in 100 mS units)
	Byte 1 - Motor off time (in 100 mS units)
	Byte 2 - Write off time (in 10 uS units)
	Byte 3 - Head settle time (in mS units)
	Byte 4 - Step rate (in mS units)
	Byte 5 - Head unload time (in 32 mS units, 32...480)
	Byte 6 - (Head load time x 2) + 1, (in 4 mS units, 4...508)

## ENTRY CONDITIONS
	HL = Address of parameter block

## EXIT CONDITIONS
	Always:
		AF BC DE HL IX corrupt
		All other registers preserved
