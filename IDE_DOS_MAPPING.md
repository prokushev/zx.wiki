IDE_DOS_MAPPING ($00F7)

       IN:  L=drive letter 'A' to 'P' (uppercase)
            BC=address of 18-byte buffer
   OUT(s):  Fc=1
            Fz=1 if not mapped (and other info not valid)
            Fz=0, mapping is as follows:
              A=unit (0 or 1), or physical device:
                      2=floppy device 0
                      3=floppy device 1
                      4=RAMdisk
              BC=partition number (if hard disk)
              buffer contains text description, or blanked if no mapping
   OUT(f):  Fc=0, A=error code

   Register status on return:
   ......../IX same
   AFBCDEHL/.. different

Returns details of the current mapping of the specified drive letter.