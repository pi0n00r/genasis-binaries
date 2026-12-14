# geNASis compatibility binaries

This source package supplies two open-source appliance utilities and the legacy
2 MiB OVMF firmware names used by geNASis Golden Gate 26.1 virtual machines.
The OVMF files are byte-for-byte copies of Debian Bookworm's
`ovmf_2022.11-6+deb12u2_all.deb`, built from Debian's `edk2` source package.
Their complete Debian copyright notice is retained in `debian/copyright`.

This package deliberately omits adapter firmware, vendor flashing executables,
and the HexOS websocket executable from the upstream binary bundle. HBA
firmware flashing therefore requires separately supplied, lawfully obtained
vendor tools and images. The operating system's disk and HBA management do not
depend on the flashing utilities.

Build with `dpkg-buildpackage -us -uc -b` on Debian 13 after installing the
packages listed in `debian/control`. Inspect the resulting package with
`dpkg-deb -c` before inclusion in an installer.
