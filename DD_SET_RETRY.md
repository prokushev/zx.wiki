# DD SET RETRY
0160h (352)

Set the try and retry count. (A value of 1 will try the operation
once, i.e. no retry.)

## ENTRY CONDITIONS
	A = Try/retry count >= 1

## EXIT CONDITIONS
	Always:
		AF BC DE HL IX corrupt
		All other registers preserved