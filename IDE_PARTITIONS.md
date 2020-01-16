IDE_PARTITIONS ($01a5)

   Requires IDEDOS v1.02+
   
       IN:  A=unit (0 or 1)
   OUT(s):  A=number of open partitions, excluding system
            HL=free partition handle, or 0
	    Fc=1

   Register status on return:
   ......../.. same
   AFBCDEHL/IX different

Returns the number of open partitions (excluding the system partition, which is always open) on the unit specified.