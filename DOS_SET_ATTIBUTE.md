# DOS SET ATTRIBUTES
0148h (328)

Set a file's attributes.

Only the file attributes f1'...f4', t1'...t3' can be set or
cleared. The interface attributes f5'...f8' are always 0.

This routine first sets the attributes specified in D, then clears
those attributes specified in E, i.e. E has priority.

## ENTRY CONDITIONS
	D = Attributes to set
		bit 0 = t3' Archive
		bit 1 = t2' System
		bit 2 = t1' Read-only
		bit 3 = f4'
		bit 4 = f3'
		bit 5 = f2'
		bit 6 = f1'
	E = Attributes to clear
		bit 0 = t3' Archive
		bit 1 = t2' System
		bit 2 = t1' Read-only
		bit 3 = f4'
		bit 4 = f3'
		bit 5 = f2'
		bit 6 = f1'
	HL = Address of filename (wildcards permitted)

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