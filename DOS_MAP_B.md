# DOS MAP B
0154h (340)

Map drive B: to unit 0 or unit 1. (This routine will fail if drive B:
has files open.)

If mapping B: to unit 0, then each time unit 0 is accessed, a check is
made that the drive mapping is correct. If it isn't, then a reverse
call to CHANGE DISK is made, to ask the user to change the disk in
unit 0.

If mapping B: to unit 1, then if unit 1 does not exist, drive B: is
disabled.

## ENTRY CONDITIONS
	C = Unit (0/1)
	HL = Address of CHANGE DISK routine if unit = 0

## EXIT CONDITIONS
	If OK:
		Carry true
		A corrupt
		HL = Address of previous CHANGE DISK routine (0 if
			none)
	Otherwise:
		Carry false
		A HL corrupt
	Always
		BC DE IX corrupt
		All other registers preserved

NOTE
	The definition of the subroutine CHANGE DISK is as shown
	ahead. Note that if you are substituting your own CHANGE DISK
	subroutine, the 'entry conditions' are the conditions passed
	to your subroutine, and the 'exit conditions' are registers
	you are allowed to corrupt.

	CHANGE DISK

	Ask the user to change the disk in unit 0.

	Wait for the user to acknowledge the change.

	ENTRY CONDITIONS
		A = Logical drive, ASCII 'A'...'P'
		HL = Address of message (page 7) terminated by FFh
			(255)

	EXIT CONDITIONS
		Always:
			AF BC DE HL IX corrupt
			All other registers preserved