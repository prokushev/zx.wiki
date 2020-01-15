# DD DRIVE STATUS
017Eh (382)

Issue a sense drive status command.

## ENTRY CONDITIONS
	C = Unit/head
		bits 0...1 = unit
		bit 2 = head
		bits 3...7 = 0

## EXIT CONDITIONS
		A = ST3 (Status register 3 of uPD765A)
	Always:
		F BC DE HL IX corrupt
		All other registers preserved
