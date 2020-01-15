# DOS REF HEAD
010Fh (271)

Point at the header data for this file.

The header data area is 8 bytes long and may be used by the caller for
any purpose whatsoever. It is available even if the file does not have
a header; however, only files with a header and opened with write
access will have the header data recorded on disk.

Note that +3 BASIC uses these 8 bytes (see the note under DOS OPEN
which gives the details). If creating a file that will subsequently be
LOADed within BASIC, then those bytes should be filled with the
relevant values.

## ENTRY CONDITIONS
	B = File number

## EXIT CONDITIONS
	If OK, but file doesn't have a header:
		Carry true
		Zero true
		A corrupt
		IX = Address of header data in page 7
	If OK, file has a header:
		Carry true
		Zero false
		A corrupt
		IX = Address of header data in page 7
	Otherwise:
		Carry false
		A = Error code
		IX corrupt
	Always:
		BC DE HL corrupt
		All other registers preserved