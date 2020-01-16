IDE_PARTITION_NEW ($00B8)

       IN:  A=unit (0 or 1)
            HL=address of 64-byte partition entry
   OUT(s):  Fc=1
            BC=partition number
   OUT(f):  Fc=0, A=error code

   Register status on return:
   ......../IX same
   AFBCDEHL/.. different

Creates a new partition on the specified IDE drive. The partition entry passed to this routine must have the name, type and largest logical sector number filled in. Optionally, the type-specific information may be filled in. On exit, the system information will have been updated.