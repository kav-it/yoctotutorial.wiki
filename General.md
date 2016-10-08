### Poky folders structure

```shell
poky                         - root of git repository
  bitbake                    - bitbake executable files (python utils)
  build                      - build results (auto created when run `source oe-init-build-env`)
  documentation              - don`t used
  scripts                    - Poky utils (e.g. oe-init-build-env)
  meta                       - Layer from OpenEmbedded (OE)
  meta-poky                  - (WTF) Layer from OpenEmbedded for Poky
  meta-selftest              - Layer for self test (used by scripts/oe-selftest)
  meta-skeleton              - This directory contains template recipes for BSP and kernel development
  meta-yocto                 - (WTF) This directory contains the configuration for the Poky reference distribution
  meta-yocto-bsp             - Yocto Project reference hardware Board Support Packages
```

### Terms

* **BitBake** - The task executor and scheduler used by the OpenEmbedded build system to build images
* **Image** - An artifact of the BitBake build process. Images are the binary output that run on specific hardware or QEMU.
* **Layer** - A collection of recipes representing the core, a BSP, or an application stack
* **Metadata** - The files that BitBake parses when building an image. In general, Metadata includes recipes, classes, and configuration files
* **Recipe** - A set of instructions for building packages
* **Classes** - Files that provide for logic encapsulation and inheritance so that commonly used patterns can be defined once and then easily used in multiple recipes. Class files are used to abstract common functionality and share it amongst multiple recipe (.bb) files
* **Package** - In the context of the Yocto Project, this term refers to a recipe's packaged output produced by BitBake
* **Task** - A unit of execution for BitBake.
* **Append Files** - Recipes used to append Metadata to other recipes are called BitBake append files. BitBake append files use the .bbappend file type suffix, while the corresponding recipes to which Metadata is being appended use the .bb file type suffix. A .bbappend file allows your layer to make additions or changes to the content of another layer's recipe without having to copy the other recipe into your layer
* **Source Directory** - This term refers to the directory structure created as a result of creating a local copy of the poky Git repository git://git.yoctoproject.org/poky or expanding a released poky tarball. **Recommended name is 'Poky'**
* **Build Directory** - This term refers to the area used by the OpenEmbedded build system for builds. The area is created when you source the setup environment script that is found in the Source Directory (i.e. oe-init-build-env or oe-init-build-env-memres). The TOPDIR variable points to the Build Directory

### Images types
* **core-image-base** - A console-only image that fully supports the target device hardware.
* **core-image-core** - An X11 image with simple applications such as terminal, editor, and file manager.
* **core-image-minimal** - A small image just capable of allowing a device to boot.
* **core-image-minimal-dev** -  A core-image-minimal image suitable for development work.
* **core-image-minimal-initramfs** -  A core-image-minimal image that has the Minimal RAM-based Initial Root Filesystem (initramfs) as part of the kernel, which allows the system to find the first “init” program more efficiently.
* **core-image-minimal-mtdutils** - A core-image-minimal image that has support for the Minimal MTD Utilities, which let the user interact with the MTD subsystem in the kernel to perform operations on flash devices.
* **core-image-basic** - A foundational basic image without support for X that can be reasonably used for customization.
* **core-image-lsb** - A core-image-basic image suitable for implementations that conform to Linux Standard Base (LSB).
* **core-image-lsb-dev** - A core-image-lsb image that is suitable for development work.
* **core-image-lsb-sdk** - A core-image-lsb that includes everything in meta-toolchain but also includes development headers and libraries to form a complete standalone SDK. See the External Development Using the Poky SDK section for more information.
* **core-image-clutter** - An image with support for the Open GL-based toolkit Clutter, which enables development of rich and animated graphical user interfaces.
* **core-image-sato** - An image with Sato support, a mobile environment and visual style that works well with mobile devices. The image supports X11 with a Sato theme and Pimlico applications and also contains terminal, editor, and file manager.
* **core-image-sato-dev** - A core-image-sato image suitable for development that also includes a native toolchain and libraries needed to build applications on the device itself. The image also includes testing and profiling tools as well as debug symbols. This image was formerly core-image-sdk.
* **core-image-sato-sdk** - A core-image-sato image that includes everything in meta-toolchain. The image also includes development headers and libraries to form a complete standalone SDK. See the External Development Using the Poky SDK section for more information.

### Machine variables
* **acpi** - This indicates that the hardware has ACPI (x86/x86_64 only)
* **alsa** - This indicates that the hardware has ALSA audio drivers
* **apm** - This    indicates   that    the hardware    uses    APM (or APM emulation)
* **bluetooth** - This    indicates   that    the hardware    has integrated  Bluetooth
* **ext2** -This    indicates   that    the hardware    has HDD or  microdrive
* **irda** - This    indicates   that    the hardware    has an  IrDA    support
* **keyboard** - This    indicates   that    the hardware    has a   keyboard
* **pci** - This    indicates   that    the hardware    has a   PCI bus
* **pcmcia** - This    indicates   that    the hardware    has PCMCIA  or  CompactFlash    sockets
* **screen** - This    indicates   that    the hardware    has a   screen
* **serial** - This    indicates   that    the hardware    has serial  support (usually    RS232)
* **touchscreen** - This indicates   that    the hardware    has a   touchscreen
* **usbgadget** - This indicates   that    the hardware    is  compatible  with    USB gadget  devices
* **usbhost** - This indicates   that    the hardware    is  compatible  with    the USB host
* **wifi** - This indicates   that    the hardware    has integrated  Wi-Fi