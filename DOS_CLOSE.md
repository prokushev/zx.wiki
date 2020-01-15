# DOS CLOSE
0109h (265)

Close a file.

Write the header (if there is one).

Write any outstanding data.

Update the directory.

Release the file number.

All opened files must eventually be closed (or abandoned). A file
number cannot be reused until it is closed (or abandoned).

## ENTRY CONDITIONS
	B = File number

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