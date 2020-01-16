IDE_SWAP_OPEN ($00D9)

       IN:  A=block size in sectors, 1 (0.5K) to 32 (16K)
            BC=max block number required
   OUT(s):  Fc=1
            IX=swap handle
   OUT(f):  Fc=0, A=error code

   Register status on return:
   ......../.. same
   AFBCDEHL/IX different

NOTE: Swap partition calls should only be used on IDEDOS v1.06+. Previous versions contained bugs, so your application should check the version using IDE_VERSION before using this call.

Locates a suitable free swap partition and opens it, returning the handle in IX. The block size specified (any multiple of 0.5K up to 16K) determines the amount of data that is swapped in and out with the other IDE_SWAP_ calls. The size of the swap partition required is calculated as (blocksize)* (max block number+1). The current block number is set to 0.