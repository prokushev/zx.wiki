IDE_IDENTIFY ($01a2)

   Requires IDEDOS v1.02+
   
       IN:  B=page for transfer
            C=unit (0 or 1)
	    HL=address of 512-byte buffer
   OUT(s):  Fc=1
            HL=end address+1 (in segment 3, for +3e)
   OUT(f):  Fc=0, A=error code

   Register status on return:
   ..BCDE../IX same
   AF....HL/.. different

Reads the 512-byte drive identity information, which can be examined to determine the drive type and manufacturer, as well as other information.

If an 8-bit interface is being used, then a successful call results in an error code of Fc=0, A=rc_8bitdata. This signifies that the first 256 bytes of the buffer contain the low bytes of each of the 256 words of the drive identity information. The high bytes are not available, except for the high byte of word 1 (number of cylinders in the default CHS translation), which is stored at byte 256. Bytes 257-511 are not valid for 8-bit interfaces.