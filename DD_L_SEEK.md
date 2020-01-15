# DD L SEEK
018Dh (397)

Seek to required track.

Retry if fails.

## ENTRY CONDITIONS
	C = Unit/head
		bits 0...1 = unit
		bit 2 = head
		bits 3...7 = 0
	D = Track
	IX = Address of XDPB

## EXIT CONDITIONS
	If OK:
		Carry true
		A corrupt
	Otherwise:
		Carry false
		A = Error report
	Always:
		BC DE HL IX corrupt
		All other registers preserved