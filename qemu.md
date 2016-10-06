### Run

```shell
runqemu	<machine> <zimage> <filesystems>
* machine - machine/architecture to be used as qemuarm, qemumips, qemuppc, qemux86 or qemux86-64
* zimage - the path to a kernel (for example, zimage-qemuarm.bin)
* filesystem - the path to an ext3 image (for example, filesystem-qemuarm.ext3) or an NFS directory
```