IDE_SWAP_EX ($00E5)

       IN:  IX=swap handle
            B=page
            HL=address
   OUT(s):  Fc=1
            HL=end address+1
   OUT(f):  Fc=0, A=error code

   Register status on return:
   ..B...../IX same
   AF.CDEHL/.. different

NOTE: Swap partition calls should only be used on IDEDOS v1.06+. Previous versions contained bugs, so your application should check the version using IDE_VERSION before using this call.

Exchanges a block of memory with the current block in the swap partition, and increments the block number (wrapping to block 0 if the end of the swap partition is encountered).