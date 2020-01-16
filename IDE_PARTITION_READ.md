IDE_PARTITON_READ ($00C4)

       IN:  A=unit (0 or 1)
            BC=partition number
            HL=address to store partition entry
   OUT(s):  Fc=1
   OUT(f):  Fc=0, A=error code

   Register status on return:
   ..BC..../IX same
   AF..DEHL/.. different

Reads a 64-byte partition entry.