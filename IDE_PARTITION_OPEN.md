IDE_PARTITION_OPEN ($00CD)

       IN:  A=unit (0 or 1)
            BC=partition number
   OUT(s):  Fc=1
            IX=partition handle
   OUT(f):  Fc=0, A=error code

   Register status on return:
   ......../.. same
   AFBCDEHL/IX different

Opens the partition specified, returning the handle in IX.