IDE_PARTITION_WINFO ($00CA)

       IN:  A=unit (0 or 1)
            BC=partition number
            HL=address of 32-byte type-specific partition information
   OUT(s):  Fc=1
   OUT(f):  Fc=0, A=error code

   Register status on return:
   ......../IX same
   AFBCDEHL/.. different

Updates the 32-byte type-specific information of the specified partition. The IDE_PARTITION_SETINFO call is recommended instead of this one.