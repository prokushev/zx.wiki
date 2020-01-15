# DOS SET MESSAGE
014Eh (334)

Enable/disable disk error messages.

This should be used to make +3DOS aware of your own ALERT subroutine.
When +3DOS detects an error, it will call your ALERT subroutine,
passing to it the values documented below. The ALERT subroutine shouls
print the text of the message that +3DOS passes it, then should wait
for the user to press a key. If the key is in the reply string (that
+3DOS also passes - version V1.0 only), then a 'ret' should be made
with A = 0, 1 or 2, or containing the character (depending on the
version of +3DOS).

## ENTRY CONDITIONS
	A = Enable/disable
		FFh (255) = enable
		00h (0) = disable
	HL = Address of ALERT routine (if enabled)

## EXIT CONDITIONS
	HL = address of previous ALERT routine (0 if none)
Always:
	AF BC DE IX corrupt
	All other registers preserved

NOTE

	Note that if you are substituting your own ALERT subroutine,
	the 'entry conditions' are the conditions passed to your
	subroutine and the 'exit conditions' are the values that your
	subroutine must produce and the registers you are allowed to
	corrupt.

	Note that there are two routine interfaces for ALERT. The
	first, (which is used in machines with +3DOS version V1.0)
	should have the entry and exit conditions shown ahead.

	ALERT (VERSION V1.0 ONLY)

	ENTRY CONDITIONS
		DE = Address of reply string (in page 7) terminated by
			FFh (255)
		HL = Address of error message (in page 7) terminated
			by FFh (255)

	EXIT CONDITIONS
			A = Reply character
		Always:
			F BC DE HL IX corrupt
			All other registers preserved

	The second version of ALERT, which allows the user to provide
	non-UK error messages and is generally more flexible, is
	present in +3DOS versions V1.1 ans upwards.

	ALERT (VERSION V1.1 AND ABOVE)

	ENTRY CONDITIONS
		B = Error number
		C = Drive, ASCII 'A'...'P'
		D = Logical track (if required for message)
		E = Logical sector (if required for message)
		HL = Address of UK error message (page 7) terminated
			by FFh (255)

	EXIT CONDITIONS
			A = Reply
				0 = cancel
				1 = retry
				2 = ignore
		Always:
			F BC DE HL IX corrupt
			All other registers preserved

	If you provide an ALERT function, you should have two
	subroutines (or one with switchable entry and exit
	conditions), and check the +3DOS version number before
	deciding which one to use.
