IDE_DRIVE ($00A9)

       IN:  A=unit (0 or 1)
   OUT(s):  Fc=1
            IX=address of unit information
   OUT(f):  Fc=0, A=error code

   Register status on return:
   ..BCDEHL/.. same
   AF....../IX different

Returns address of IDE unit information. Can be used to detect if a unit is present or not (by success or failure of this call).