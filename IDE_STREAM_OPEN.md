IDE_STREAM_OPEN ($0056)

       IN:  A=stream number
            DE=address of string specifying channel to open
            BC=length of string specifying channel to open
   OUT(s):  Fc=1
   OUT(f):  Fc=0
            A=+3 BASIC error code: $17=invalid stream, $0e=invalid filename

   Register status on return:
   ......../.. same
   AFBCDEHL/IX different

NOTE: This call must be made with the ROM2/5/2/0 memory configuration, not the normal DOS configuration. The stack must be located between STKEND and RAMTOP (the normal position for +3 BASIC). The error codes returned are +3 BASIC codes, not +3DOS errors.

Opens stream A to the channel specified by the string at DE, length BC. The string provided can be anything accepted by the BASIC OPEN # command.

On ResiDOS, this call is not implemented and returns an error. Use RESI_STREAM_OPEN instead.