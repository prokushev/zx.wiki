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

## Calling convention

[[doscall]]

## Entry point
0100h (256)

## Entry conditions
	None

## Exit conditions
	If OK:
		Carry true
		A corrupt
	Otherwise:
		Carry false
		A=Error code
	Register status on return:
		......../.. same
		AFBCDEHL/IX different
