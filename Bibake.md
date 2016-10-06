### Execute flow

1 Execute "source oe-init-build-env"
    1 Set enviroments (BUILDDIR, BB_ENV_EXTRAWHITE)
1.2 Add to PATH "${OEROOT}/scripts" and "$BITBAKEDIR/bin"
1.3 Create dir for builds (default 'build' or see 2nd params)
1.4 Create dir 'conf'. Copy to here template conf from 'meta-yocto/conf/bblayer.conf.sample"
1.5 Set current directory as "build directory" (important)

2 Run 'bitbake <image>'
2.1 Create config params based on enviroment variables and command arguments
2.2 Find file '*/conf/bblayers.conf' from 'BUIDLDIR' to up directories and parse it
2.3 Parse layers files
2.4 Parse "/meta/conf/bitbake.conf"
2.5 Run UI main loop (default 'knotty')    