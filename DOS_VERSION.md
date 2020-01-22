# DOS VERSION

## Description

Get the DOS issue and version numbers.

## Calling convention

doscall

## Entry point

0103h (259)

## Entry conditions

	None

## Exit conditions

		D=Issue
		E=Version (within issue)
		Fc=1 if success
		Fs=1 if IDEDOS installed
	Always:
		AF BC HL IX corrupt
		All other registers preserved

    AFBCDEHL/AF'/BC'/DE'/HL'/IX/IY
    ......../.../.../.../.../../.. Same
    ......../.../.../.../.../../.. Different
