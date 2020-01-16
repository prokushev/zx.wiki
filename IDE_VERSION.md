IDE_VERSION ($00A0)

       IN:  -
      OUT:  D=version, E=sub-version
            Fc=1, success

      Register status on return:
      A.BC..HL/IX same
      .F..DE../.. different

Returns IDEDOS version information.