IDE_PARTITION_CLOSE ($00D0)

       IN:  IX=partition handle
   OUT(s):  Fc=1

   Register status on return:
   ..BCDEHL/.. same
   AF....../IX different

Closes the partition referred to by IX.

NOTE: Applications/operating systems must ensure that no files remain open on the partition before closing it.