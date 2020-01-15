# DOS SET DRIVE
12Dh (301)

Set the default drive (i.e. the drive implied by all filenames that do
not specify a drive).

The default drive is initially A:.

Does not access the drive, but merely checks that there is a driver
for it (which does not imply that the drive exists).

This only affects routines that take filename parameters.

## ENTRY CONDITIONS
	A = Drive, ASCII 'A'...'P' (FFh (255) = get default drive)

## EXIT CONDITIONS
	If OK:
		Carry true
		A = Default drive
	Otherwise:
		Carry false
		A = Error code
	Always:
		BC DE HL IX corrupt
		All other registers preserved