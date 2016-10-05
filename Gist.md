### List layers

```shell
user@user-pc:~/work/poky$ ls -d1 meta*
meta
meta-poky
meta-selftest
meta-skeleton
meta-yocto
meta-yocto-bsp
'''

### List distros

```shell
user@user-pc:~/work/poky$ ls -1 meta*/conf/distro/*.conf
meta/conf/distro/defaultsetup.conf
meta-poky/conf/distro/poky-bleeding.conf
meta-poky/conf/distro/poky.conf
meta-poky/conf/distro/poky-lsb.conf
meta-poky/conf/distro/poky-tiny.conf
'''