IDE_PARTITION_INIT ($00BB)

       IN:  A=unit (0 or 1)
            BC=partition number
            L=fill byte
            IX=max logical sector to initialise (0=all)
   OUT(s):  Fc=1
   OUT(f):  Fc=0, A=error code

   Register status on return:
   ......../IX same
   AFBCDEHL/.. different

Initialises sectors in the specified partition. Logical 512-byte sectors from 0 to IX are filled with the byte value in L. If IX=0, the entire partition is initialised.

NOTE: This call only works correctly for partitions up to 16Gb in size.