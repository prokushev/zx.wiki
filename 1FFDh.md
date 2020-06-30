# 1FFDH

  0001 ---- ---- --0-

The +3 uses I/O port 1FFDh for some ROM and RAM switching, floppy disk motor control and parralel port control. The
bit field for this address is as follows:

	D0...D1		- ROM/RAM switching
	D2		- Affects whether D0...D1 work on RAM/ROM
	D3		- Disk motor
	D4		- Parallel port strobe (active low)

Copy of port output byte must be maintained in BANK678 system variable.