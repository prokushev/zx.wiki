IDE_SECTOR_READ ($00AC)

       IN:  IX=partition handle
            B=page for transfer
            HL=address
            CDE=logical 512-byte sector number
   OUT(s):  Fc=1
            HL=end address+1 (in segment 3, for +3e)
   OUT(f):  Fc=0, A=error code

   Register status on return:
   ..BC..../IX same
   AF..DEHL/.. different

Low-level sector read.