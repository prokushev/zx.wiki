IDE_PARTITION_ERASE ($00BE)

       IN:  A=unit (0 or 1)
            BC=partition number
   OUT(s):  Fc=1
   OUT(f):  Fc=0, A=error code

   Register status on return:
   ......../IX same
   AFBCDEHL/.. different

Deletes the partition specified.