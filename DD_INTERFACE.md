# DD INTERFACE
0157h (343)

Is the floppy disk drive interface present? (This information is also
held by BASIC in bit 4 of the FLAGS3 system variable.)

## ENTRY CONDITIONS
	None

## EXIT CONDITIONS
	If present:
		Carry true
	Otherwise:
		Carry false
	Always:
		A BC DE HL IX corrupt
		All other registers preserved
