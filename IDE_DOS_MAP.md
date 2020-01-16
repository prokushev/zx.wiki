IDE_DOS_MAP ($00F1)

       IN:  A=unit (0 or 1), or physical device:
                    2=floppy device 0
                    3=floppy device 1
                    4=RAMdisk
            BC=partition number

            For +3e:
              L=drive letter 'A' to 'P' (uppercase)
              If bit 6 of FLAGS3 is set, this mapping will become permanent,
              and take effect at boot

            For ResiDOS:
              L=drive letter 'A' to 'P', or 'a' to 'p'
              If the drive letter is lowercase, this mapping will become permanent,
              and take effect at boot

   OUT(s):  Fc=1
   OUT(f):  Fc=0, A=error code

   Register status on return:
   ......../IX same
   AFBCDEHL/.. different

Maps a +3DOS drive to the specified partition or physical device (doing this causes the partition to be opened for that drive).