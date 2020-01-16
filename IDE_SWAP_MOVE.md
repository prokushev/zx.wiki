IDE_SWAP_MOVE ($00EB)

       IN:  IX=swap handle
            BC=block number
   OUT(s):  Fc=1
   OUT(f):  Fc=0, A=error code

   Register status on return:
   ..BCDEHL/IX same
   AF....../.. different

NOTE: Swap partition calls should only be used on IDEDOS v1.06+. Previous versions contained bugs, so your application should check the version using IDE_VERSION before using this call.

Sets the current block number in the swap partition.