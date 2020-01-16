IDE_PARTITION_RENAME ($00C1)

       IN:  A=unit (0 or 1)
            BC=partition number
            HL=addr of new name (16 bytes, padded with spaces)
   OUT(s):  Fc=1
   OUT(f):  Fc=0, A=error code

   Register status on return:
   ......../IX same
   AFBCDEHL/.. different

Renames the partition specified.