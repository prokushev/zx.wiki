IDE_STREAM_OUT ($005f)

       IN:  required stream has been made current via $1601 in ROM 3
            C=byte
   OUT(s):  -
   OUT(f):  does not return, +3 BASIC error is caused

   Register status on return:
   ......../.. same
   AFBCDEHL/IX different

NOTE: This call must be made with the ROM2/5/2/0 memory configuration, not the normal DOS configuration. The stack must be located between STKEND and RAMTOP (the normal position for +3 BASIC). Any errors result in a +3 BASIC error being invoked, and no return is made to the caller. Before calling this routine, the desired stream must be made current by calling routine $1601 in ROM 3 with A=stream number.

Outputs a character to the current stream.

On ResiDOS, this call is not implemented and returns an error. Use RESI_STREAM_OUT instead.