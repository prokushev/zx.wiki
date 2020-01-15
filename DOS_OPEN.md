# DOS OPEN
0106h (262)

Create and/or open a file

There is a choice of action depending on whether or not the file
already exists. The choices are 'open action' or 'create action', and
are specified in DE. If the file already exists, then the open action
is followed; otherwise the create action is followed.

Open action

	0. Error - File already exists.

	1. Open the file, read the header (if any). Position file
	   pointer after header.

	2. Open the file, ignore any header. Position file pointer at
	   000000h (0).

	3. Assume given filename is 'filename.type'. Erase
	   'filename.BAK' (if it exists). Rename 'filename.type' to
	   'filename.BAK'. Follow create action.

	4. Erase existing version. Follow create action.

Create action

	0. Error - File does not exist.

	1. Create and open new file with a header. Position file
	   pointer after header.

	2. Create and open new file without a header. Position file
	   pointer at 000000h (0).

(Example: To simulate the tape action of... 'if the file exists open
it, otherwise create it with a header', set open action = 1, create
action = 1.)

(Example: To open a file and report an error if it does not exist, set
open action = 1, create action = 0.)

(Example: To create a new file with a header, first renaming any
existing version to '.BAK', set open action = 3, create action = 1.)

Files with headers have their EOF position recorded as the smallest
byte position greater than all written byte positions.

Files without headers have their EOF position recorded as the byte at
the start of the smallest 128 byte record position greater than all
written record positions.

Soft-EOF is the character 1Ah (26) and is nothing to do with the EOF
position, only the routine DOS BYTE READ knows about soft-EOF.

The header data area is 8 bytes long and may be used by the caller for
any purpose whatsoever. If open action = 1, and the file exists (and
has a header), then the header data is read from the file, otherwise
the header data is zeroised. The header data is available even if the
file does not have a header. Call DOS REF HEAD to access the header
data.

Note that +3 BASIC makes use of the first 7 of these 8 bytes as
follows:

+---------------+-------+-------+-------+-------+-------+-------+-------+
| BYTE		|   0	|   1	|   2	|   3	|   4	|   5	|   6	|
+---------------+-------+-------+-------+-------+-------+-------+-------+
| Program	    0	file length	8000h or LINE	offset to prog	|
| Numeric array	    1	file length	xxx	name	xxx	xxx	|
| Character array   2	file length	xxx	name	xxx	xxx	|
| CODE or SCREEN$   3	file length	load address	xxx	xxx	|
+-----------------------------------------------------------------------+

(xxx = doesn't matter)

If creating a file that will subsequently be LOADed within BASIC, then
these bytes should be filled with the relevant values.

If the file is opened with exclusive-write or exclusive-read-write
access (and the file has a header), then the header is updated when
the file is closed.

A file that is already open for shared-read access on another file
number may only be opened for shared-read access on this file number.

A file that is already open for exclusive-read or exclusive-write or
exclusive-read-write access on another file number may not be opened
on this file number.

## ENTRY CONDITIONS
	B = File number 0...15
	C = Access mode required
		Bits 0...2 values:
			1 = exclusive-read
			2 = exclusive-write
			3 = exclusive-read-write
			5 = shared-read
		Bits 3...7 = 0 (reserved)
	D = Create action
	E = Open action
	HL = Address of filename (no wildcards)

## EXIT CONDITIONS
	If file newly created:
		Carry true
		Zero true
		A corrupt
	If existing file opened:
		Carry true
		Zero false
		A corrupt
	Otherwise:
		Carry false
		A = Error code
	Always:
		BC DE HL IX corrupt
		All other registers preserved
