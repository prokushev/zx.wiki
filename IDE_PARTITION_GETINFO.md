IDE_PARTITION_GETINFO ($00D3)

       IN:  A=unit (0 or 1)
            BC=partition number
            L=offset of byte to return (0..31) in type-specific info
   OUT(s):  Fc=1
            A=byte value
            Fz=1 if A=0, otherwise Fz=0
   OUT(f):  Fc=0, A=error code

   Register status on return:
   ..BC..../IX same
   AF..DEHL/.. different

Reads the specified byte in the type-specific information section of the partition.