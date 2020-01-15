# DOS GET 1346
013Ch (316)

Get the current location of the cache and RAMdisk.

Pages 1, 3, 4, 6 are considered as an array of 128 sector buffers
(numbered 0...127), each of 512 bytes. The cache and RAMdisk occupy
two separate (contiguous) areas of this array.

Any unused sector buffers may be used by the caller.

Note that the sizes may be smaller than those specified in DOS SET
1346, as there is an (unpublished) maximum size of cache and a minimum
size of RAMdisk (4 sectors).

## ENTRY CONDITIONS
	None

## EXIT CONDITIONS
		D = First buffer of cache
		E = Number of cache sector buffers
		H = First buffer of RAMdisk
		L = Number of RAMdisk sector buffers
	Always:
		AF BC IX corrupt
		All other registers preserved
