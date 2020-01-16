IDE_DOS_UNMAP ($00F4)

       IN:  For +3e:
              L=drive letter 'A' to 'P' (uppercase)
              If bit 6 of FLAGS3 is set, any permanent mapping to this drive
              letter will also be removed

            For ResiDOS:
              L=drive letter 'A' to 'P', or 'a' to 'p'
              If the drive letter is lowercase, any permanent mapping to this
              drive letter will also be removed

   OUT(s):  Fc=1
   OUT(f):  Fc=0, A=error code

   Register status on return:
   ......../IX same
   AFBCDEHL/.. different

Removes the mapping from the specified drive (closing any partition as necessary).