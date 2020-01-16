IDE_PARTITION_SETINFO ($00D6)

       IN:  A=unit (0 or 1)
            BC=partition number
            L=offset of byte to set (0..31) in type-specific info
            H=byte value
   OUT(s):  Fc=1
   OUT(f):  Fc=0, A=error code

   Register status on return:
   ..BC..../IX same
   AF..DEHL/.. different

Writes the specified byte into the type-specific information of the partition.