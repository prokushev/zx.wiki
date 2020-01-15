# DOS OPEN DRIVE
014Bh (331)

Open the disk in this drive as a single file.

The whole disk is presented as a single file regardless of any real
files on the disk. This routine can be used to examine/poke
directories, files, etc. It should not be used by the uninitiated, the
faint hearted, or by anyone who values their files!

Sets file pointer to 000000h (0).

If there are any files open on this drive from other file numbers with
shared-read access, then the disk can only be opened with shared-read
access from this file number.

If there are any file open on this drive from other file numbers with
exclusive access, then the disk cannot be opened from this file
number.

## ENTRY CONDITIONS
	A = Drive, ASCII 'A'...'P'
	B = File number
	C = Access mode required
		Bits 0...2 values:
			1 = exclusive-read
			2 = exclusive-write
			3 = exclusive-read-write
			5 = shared-read
			(all other bit settings reserved)
		Bits 3...7 = 0 (reserved)

## EXIT CONDITIONS
	If OK:
		Carry true
		A corrupt
	Otherwise:
		Carry false
		A = Error code
	Always:
		BC DE HL corrupt
		All other registers preserved
