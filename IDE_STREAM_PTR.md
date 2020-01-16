IDE_STREAM_PTR ($0062)

       IN:  required stream has been made current via $1601 in ROM 3
            B=reason code:
               0=get stream pointer
               1=set stream pointer
               2=get stream extent
            DEHL=pointer, for B=1 only
   OUT(s):  DEHL=pointer, for B=0 only
            DEHL=extent, for B=2 only
   OUT(f):  does not return, +3 BASIC error is caused

   Register status on return:
   ......../.. same
   AFBCDEHL/IX different

NOTE: This call must be made with the ROM2/5/2/0 memory configuration, not the normal DOS configuration. The stack must be located between STKEND and RAMTOP (the normal position for +3 BASIC). Any errors result in a +3 BASIC error being invoked, and no return is made to the caller. Before calling this routine, the desired stream must be made current by calling routine $1601 in ROM 3 with A=stream number.

Sets or gets the requested pointer or extent associated with the current stream. This operation is only supported on some extended channels.

On ResiDOS, this call is not implemented and returns an error. Use RESI_STREAM_PTR instead.