# DD L DPB
018Ah (394)

Initialise a DPB for a given format.

This routine does not affect or consider the freeze flag.

## ENTRY CONDITIONS
	IX = Address of destination DPB
	HL = Address of source disk specification

## EXIT CONDITIONS
	If OK:
		Carry true
		A = Disk type recorded on disk
		DE = Size of allocation vector
		HL = Size of hash table
	If bad format:
		Carry false
		A = Error code
		DE HL corrupt
	Always:
		BC IX corrupt
		All other registers preserved