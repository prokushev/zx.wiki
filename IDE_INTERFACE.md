IDE_INTERFACE ($00A3)

       IN:  -
      OUT:  A=number of drives detected (0 to 2)

      Register status on return:
      ......../IX same
      AFBCDEHL/.. different

Initialises the IDE interface and detects the number of drives.

This call is for internal use only, and results are only valid when it is the first IDE call made after a reset.

Instead of using this call, applications should use the IDE_DRIVE call to detect whether a particular unit is present.