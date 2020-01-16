IDE_PARTITION_WRITE ($00C7)

       IN:  A=unit (0 or 1)
            BC=partition number
            HL=address of partition entry
   OUT(s):  Fc=1
   OUT(f):  Fc=0, A=error code

   Register status on return:
   ..BC..../IX same
   AF..DEHL/.. different

Writes a 64-byte partition entry.

This call is for internal use only. Applications should use the IDE_PARTITION_WINFO, IDE_PARTITION_SETINFO and IDE_PARTITION_RENAME calls instead.