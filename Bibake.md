### Execute flow

1 Execute "source oe-init-build-env"
* Set enviroments (BUILDDIR, BB_ENV_EXTRAWHITE)
* Add to PATH "${OEROOT}/scripts" and "$BITBAKEDIR/bin"
* Create dir for builds (default 'build' or see 2nd params)
* Create dir 'conf'. Copy to here template conf from 'meta-yocto/conf/bblayer.conf.sample"
* Set current directory as "build directory" (important)

2 Run 'bitbake <image>'
* Create config params based on enviroment variables and command arguments
* Find file '*/conf/bblayers.conf' from 'BUIDLDIR' to up directories and parse it
* Parse layers files
* Parse "/meta/conf/bitbake.conf"
* Run UI main loop (default 'knotty')    