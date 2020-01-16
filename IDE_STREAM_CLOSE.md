IDE_STREAM_CLOSE ($0059)

       IN:  A=stream number
   OUT(s):  Fc=1
   OUT(f):  Fc=0
            A=+3 BASIC error code: $17=invalid stream, $12=invalid I/O device

   Register status on return:
   ......../.. same
   AFBCDEHL/IX different

NOTE: This call must be made with the ROM2/5/2/0 memory configuration, not the normal DOS configuration. The stack must be located between STKEND and RAMTOP (the normal position for +3 BASIC). The error codes returned are +3 BASIC codes, not +3DOS errors.

Closes the channel attached to stream A. If A is one of the standard streams 0..3, then the default channel is re-attached to it after closing.

On ResiDOS, this call is not implemented and returns an error. Use RESI_STREAM_CLOSE instead.