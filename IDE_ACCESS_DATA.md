IDE_ACCESS_DATA ($019f)

   Requires IDEDOS v1.01+
   
       IN:  HL=source address
            DE=destination address
	    BC=length
   OUT(s):  Fc=1 (always succeeds on ResiDOS)
   OUT(f):  Fc=0, A=error code (rc_notimp on +3e)

   Register status on return:
   ......../IX same
   AFBCDEHL/.. different

This call is provided so that data which exists in the ResiDOS memory can be read or written by programs. Such addresses are referred to in the +3DOS documentation as being "in page 7". Instead, use this call, with the provided address as the source or destination, and your own buffer as the other address.

On the +3e, this call is not implemented and returns an error.