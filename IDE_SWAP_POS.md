IDE_SWAP_POS ($00E8)

       IN:  IX=swap handle
   OUT(s):  Fc=1
            BC=block number
   OUT(f):  Fc=0, A=error code

   Register status on return:
   ....DEHL/IX same
   AFBC..../.. different

NOTE: Swap partition calls should only be used on IDEDOS v1.06+. Previous versions contained bugs, so your application should check the version using IDE_VERSION before using this call.

Returns the number of the current block in the swap partition.