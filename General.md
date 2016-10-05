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
