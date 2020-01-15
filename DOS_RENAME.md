# DOS RENAME
0127h (295)

Rename an existing file.

File must not be open on any file number. A file with the new filename
must not exist. The new name must specify, or default to, the sme
drive as the old name.

## ENTRY CONDITIONS
	DE = Address of new filename (no wildcards)
	HL = Address of old filename (no wildcards)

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