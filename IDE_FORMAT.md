IDE_FORMAT ($00B2)

       IN:  A=unit (0 or 1)
            BC=max partition number to allow (must be >2)
            IX=cylinders
            H=heads (v1.03+: bit 7=enable disk sharing mode)
            L=sectors per track
   OUT(s):  Fc=1
   OUT(f):  Fc=0, A=error

   Register status on return:
   ......../.. same
   AFBCDEHL/IX different

Formats an IDE drive.

From v1.03 onwards, if bit 7 of H is set, then IDEDOS starts at cylinder 0, head 1, sector 1. This leaves the boot sector intact, allowing the drive to be shared with PC partitioning schemes.