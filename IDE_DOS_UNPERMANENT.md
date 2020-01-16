IDE_DOS_UNPERMANENT ($00FA)

       IN:  L=drive letter 'A' to 'P' (uppercase)
   OUT(s):  Fc=1
   OUT(f):  Fc=0, A=error code

   Register status on return:
   ......../IX same
   AFBCDEHL/.. different

Removes any permanent mapping for the specified drive letter.