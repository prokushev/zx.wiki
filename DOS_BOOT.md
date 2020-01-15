# DOS BOOT
012Ah (298)

Boot from disk.

This routine loads a single bootstrap sector from the disk in drive A:
into memory and enters it. This is for loading games or other
operating systems.

Bootstrap environment:

	C000h...FFFFh (49152...65535)	- Page 3
	8000h...BFFFh (32768...49151)	- Page 6
	4000h...7FFFh (16384...32767)	- Page 7
	0000h...3FFFh (0...16383)	- Page 4

The bootstrap sector is on side 0, track 0, sector 1. It is loaded at
FE00h (65024) and entered at FE10h (65040). Interrupts are disabled.
SP is at FE00h (65024). The sum of all bytes in the sector must equal
3 MOD 256 (byte 15 can be set to the required value to achieve this).

## ENTRY CONDITIONS
	None

## EXIT CONDITIONS
	If OK:
		No exit (as the bootstrap will be entered)
	Otherwise:
		Carry false
		A = Error code
	Always:
		BC DE HL IX corrupt
		All other registers preserved
