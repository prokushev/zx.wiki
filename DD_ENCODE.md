# DD ENCODE
0184h (388)

Set the copy protection ENCODE subroutine.

Copy protected disks have some of their track and sector numbers
encoded on disk. Before each disk access, the ENCODE subroutine is
called to encode the physical track and sector numbers.

These encoded track and sector numbers must match those in the sector
identifier.

Note that tracks 0...2 on either side of a disk should not be encoded.

## ENTRY CONDTIONS
	A = Enable/disable
		00h (0) = disable
		FFh (255) = enable
	HL = (If enabled) address of ENCODE subroutine

## EXIT CONDITIONS
		HL = Address of previous ENCODE subroutine (0 if none)
	Always:
		AF BC DE IX corrupt
		All other registers preserved

NOTE
	The definition of the subroutine ENCODE is as shown ahead.
	Note that if you are substituting your own ENCODE subroutine,
	the 'entry conditions' are the conditions passed to your
	subroutine, and the 'exit conditions' are the values that your
	subroutine must produce and the registers you are allowed to
	corrupt.

	ENCODE

	ENTRY CONDITIONS
		C = Unit/side
			bits 0...1 = unit
			bit 2 = side
			bits 3...7 = 0
		D = Physical track
		E = Physical sector
		IX = Address of DPB

	EXIT CONDITIONS
			D = Encoded physical track
			E = Encoded physical sector
		Always:
			AF corrupt
			All other registers preserved