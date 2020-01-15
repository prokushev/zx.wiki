# DOS CATALOG
011Eh (286)

Fills a buffer with part of the directory (sorted).

The filename specifies the drive, user and a (possibly ambiguous)
filename.

Since the size of a directory is variable (and may be quite large),
this routine permits the directory to be catalogued in a number of
small sections. The caller passes a buffer pre-loaded with the first
required filename, or zeroes for the start of the directory. The
buffer is loaded with part (or all, if it fits) of the directory
sorted in ASCII order. If more of the directory is required, this
routine is re-called with the buffer re-initialised with the last file
previously returned. This procedure is followed repeatedly until all
of the directory has been catalogued.

Note that +3DOS format disks (which are the same as single-sided,
single track AMSTRAD PCW range format disks) may have a maximum of 64
directory entries.

Buffer format:

	Entry 0
	Entry 1
	Entry 2
	Entry 3
	...to...
	Entry n

Entry 0 must be preloaded with the first 'filename.type'
required. Entry 1 will contain the first matching filename greater
than the preloaded entry (if any). A zeroised preload entry is OK.

If the buffer is too small for the directory, this routine can be
called again with entry 0 replaced by entry n to fetch the next part
of the directory.

Entry format (13 bytes long):

	Bytes 0...7	- Filename (ASCII) left justified, space
			   filled
	Bytes 6...10	- Type (ASCII) left justified, space filledd
	Bytes 11...12	- Size in kilobytes (binary)

The file size is the amount of disk space allocated to the file, not
necessarily the same as the amount used by the file.

## ENTRY CONDITIONS
	B = n+1, size of buffer in entries, >=2
	C = Filter
		bit 0 = include system files (is set)
		bits 1...7 = 0 (reserved)
	DE = Address of buffer (first entry initialised)
	HL = Address of filename (wildcards permitted)

## EXIT CONDITIONS
	If OK:
		Carry true
		A corrupt
		B = Number of completed entries in buffer, 0...n.
		    (If B = n, there may be more to come).

	Otherwise:
		Carry false
		A = Error code
		B corrupt
	Always:
		C DE HL IX corrupt
		All other registers preserved
