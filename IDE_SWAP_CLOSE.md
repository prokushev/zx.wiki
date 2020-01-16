IDE_SWAP_CLOSE ($00DC)

       IN:  IX=swap handle
   OUT(s):  Fc=1

   Register status on return:
   ..BCDEHL/.. same
   AF....../IX different

NOTE: Swap partition calls should only be used on IDEDOS v1.06+. Previous versions contained bugs, so your application should check the version using IDE_VERSION before using this call.

Closes the swap partition specified.