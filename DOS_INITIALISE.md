# DOS INITIALISE

## Description

Initialise +3DOS.
Initialise disk drivers.
Initialise cache and the RAMdisk.
All files closed.
All drives logged out.
Default drive A: (if disk interface present), else M:.
Default user 0.
Retry count 15.
Error messages disabled.

## CALLING CONVENTION

[[doscall]]

## ENTRY POINT
0100h (256)

## ENTRY CONDITIONS
	None

## EXIT CONDITIONS
	If OK:
		Carry true
		A corrupt
	Otherwise:
		Carry false
		A=Error code
	Always:
		BC DE HL IX corrupt
		All other registers preserved