# DOS SET USER
0130h (304)

Set the default user area, i.e. the user area implied by all filenames
that do not specify a user number.

The default user number is intially 0.

This only affects routines that take filename parameters.

## ENTRY CONDITIONS
	A = User 0...15 (FFh (255) = get default user)

## EXIT CONDITIONS
	If OK:
		Carry true
		A = Default user
	Otherwise:
		Carry false
		A = Error code
	Always:
		BC DE HL IX corrupt
		All other registers preserved