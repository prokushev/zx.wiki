IDE_SNAPLOAD ($00FD)

       IN:  HL=filespec, terminated with $ff
            BC=routine address (0=place routine on stack)
   OUT(s):  Does not return if successful
   OUT(f):  Fc=0, A=error code

   Register status on return:
   ......../.. same
   AFBCDEHL/IX different

Loads and runs a Z80 snapshot file.