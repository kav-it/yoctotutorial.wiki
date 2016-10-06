### List layers 1

```shell
user@user-pc:~/work/poky$ ls -d1 meta*
meta
meta-poky
meta-selftest
meta-skeleton
meta-yocto
meta-yocto-bsp
```

### List layers 2
```shell
user@user-pc:~/work/poky/build$ bitbake-layers show-layers
layer                 path                                      priority
==========================================================================
meta                  /home/user/work/poky/meta                 5
meta-poky             /home/user/work/poky/meta-poky            5
meta-yocto-bsp        /home/user/work/poky/meta-yocto-bsp       5
```

### List distros

```shell
user@user-pc:~/work/poky$ ls -1 meta*/conf/distro/*.conf
meta/conf/distro/defaultsetup.conf
meta-poky/conf/distro/poky-bleeding.conf
meta-poky/conf/distro/poky.conf
meta-poky/conf/distro/poky-lsb.conf
meta-poky/conf/distro/poky-tiny.conf
```

### List images

```shell
user@user-pc:~/work/poky$ ls meta*/recipe*/images/*.bb
meta/recipes-core/images/build-appliance-image_14.0.0.bb
meta/recipes-core/images/core-image-base.bb
meta/recipes-core/images/core-image-minimal.bb
meta/recipes-core/images/core-image-minimal-dev.bb
meta/recipes-core/images/core-image-minimal-initramfs.bb
meta/recipes-core/images/core-image-minimal-mtdutils.bb
meta/recipes-extended/images/core-image-full-cmdline.bb
meta/recipes-extended/images/core-image-kernel-dev.bb
meta/recipes-extended/images/core-image-lsb.bb
meta/recipes-extended/images/core-image-lsb-dev.bb
meta/recipes-extended/images/core-image-lsb-sdk.bb
meta/recipes-extended/images/core-image-testmaster.bb
meta/recipes-extended/images/core-image-testmaster-initramfs.bb
meta/recipes-graphics/images/core-image-clutter.bb
meta/recipes-graphics/images/core-image-directfb.bb
meta/recipes-graphics/images/core-image-weston.bb
meta/recipes-graphics/images/core-image-x11.bb
meta/recipes-rt/images/core-image-rt.bb
meta/recipes-rt/images/core-image-rt-sdk.bb
meta/recipes-sato/images/core-image-sato.bb
meta/recipes-sato/images/core-image-sato-dev.bb
meta/recipes-sato/images/core-image-sato-sdk.bb
meta/recipes-sato/images/core-image-sato-sdk-ptest.bb
meta-selftest/recipes-test/images/error-image.bb
meta-selftest/recipes-test/images/oe-selftest-image.bb
meta-selftest/recipes-test/images/test-empty-image.bb
meta-selftest/recipes-test/images/wic-image-minimal.bb
meta-skeleton/recipes-multilib/images/core-image-multilib-example.bb
```

### List the architectures available for BSP creation 

```Shell
user@user-pc:~/work/poky$ yocto-bsp list karch
Architectures available:
    powerpc
    x86_64
    mips
    arm
    i386
    qemu
    mips64
```