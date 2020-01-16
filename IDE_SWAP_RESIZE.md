IDE_SWAP_RESIZE ($00EE)

       IN:  IX=swap handle
            A=new block size in sectors 1 (0.5K) to 32 (16K)
            BC=max block number required
   OUT(s):  Fc=1
   OUT(f):  Fc=0, A=error code

   Register status on return:
   ......../IX same
   AFBCDEHL/.. different

NOTE: Swap partition calls should only be used on IDEDOS v1.06+. Previous versions contained bugs, so your application should check the version using IDE_VERSION before using this call.

Changes the block size of the currently open swap partition specified. You must specify the largest block number of the new size required; if this is out of range, an error will occur and the swap partition will be unchanged. If successful, the current block number will be reset to 0.