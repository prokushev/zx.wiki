# DD FORMAT
016Ch (364)

Format a track. (Uses the uPD765A format track command.)

Buffer contains 4 bytes for each sector as follows:

	C - Track number	(0...39)
	H - Head number		(always 0 on the +3's single-sided
				drives)
	R - Sector number	(0...255)
	N - Log2(sector size)-7	(2 for 512 byte sectors)

## ENTRY CONDITIONS
	B = Page for C000h (49152)...FFFFh (65535)
	C = Unit (0/1)
	D = Logical track, 0 base
	E = Filler byte, usually E5h (229)
	HL = Address of format buffer
	IX = Address of XDPB

## EXIT CONDITIONS
	If OK:
		Carry true
		A corrupt
	Otherwise:
		Carry false
		A = Error code
	Always:
		BC DE HL IX corrupt
		All other registers preserved