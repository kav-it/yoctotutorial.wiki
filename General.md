### Poky folders structure

```shell
poky                         - root of git repository
  bitbake                    - bitbake executable files (python utils)
  build                      - build results (auto created when run `source oe-init-build-env`)
  documentation              - don`t used
  scripts                    - Poky utils (f.e. oe-init-build-env)
  meta                       - Layer from OpenEmbedded (OE)
  meta-poky                  - (WTF) Layer from OpenEmbedded for Poky
  meta-selftest              - Layer for self test (used by scripts/oe-selftest)
  meta-skeleton              - This directory contains template recipes for BSP and kernel development
  meta-yocto                 - (WTF) This directory contains the configuration for the Poky reference distribution
  meta-yocto-bsp             - Yocto Project reference hardware Board Support Packages
```

### Terms

* Image - An artifact of the BitBake build process. Images are the binary output that run on specific hardware or QEMU.