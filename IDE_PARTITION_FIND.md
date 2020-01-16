IDE_PARTITION_FIND ($00B5)

       IN:  A=unit (0 or 1)
            HL=addr of name of partition to find (16 bytes, padded with spaces)
   OUT(s):  Fc=1
            BC=partition number
   OUT(f):  Fc=0, A=error code

   Register status on return:
   ......../IX same
   AFBCDEHL/.. different

Returns the partition number for the partition name supplied at HL. The search is not case-sensitive, and takes place only on the specified IDE unit.