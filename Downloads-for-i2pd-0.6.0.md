Perhaps these will be of use until official binaries are made available.

**Note**: Unless you want to report a problem with the binaries themselves,
bugs should be reported on the [Privacy Solutions Bug
Tracker](https://track.privacysolutions.no/). You _can_ report them to me but
chances that I'll be able to help are slim to none.

(*I'm just compiling these unofficial binaries to make it easier for users to
try this software; I am not a member of the PS organization at this time.*)

Windows
-------

* [i2pd 0.6.0 (x86/x64)](https://github.com/kytvi2p/i2pd/releases/download/0.6.0/setup_i2pd_v0.6.0.exe) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.6.0/setup_i2pd_v0.6.0.exe.sig)

The installer for Windows includes both x64 and x86 binaries. On x64 systems
the x64 binary will be installed; on x86 systems the x86 binary will be
installed.

Linux
-----

* [i2pd 0.6.0 (x64)](https://github.com/kytvi2p/i2pd/releases/download/0.6.0/i2pd-0.6.0_amd64.tar.xz) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.6.0/i2pd-0.6.0_amd64.tar.xz.sig)
* [i2pd 0.6.0 (x86)](https://github.com/kytvi2p/i2pd/releases/download/0.6.0/i2pd-0.6.0_i386.tar.xz) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.6.0/i2pd-0.6.0_i386.tar.xz.sig)
* [i2pd 0.6.0 (armv6 armhf (RaPi))](https://github.com/kytvi2p/i2pd/releases/download/0.6.0/i2pd-0.6.0_RaPi.tar.xz) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.6.0/i2pd-0.6.0_RaPi.tar.xz.sig)
* [i2pd 0.6.0 (source code)](https://github.com/kytvi2p/i2pd/archive/0.6.0.tar.gz)

Packages for [Debian](http://deb.i2p2.no) and [Ubuntu](https://launchpad.net/~i2p-maintainers/+archive/ubuntu/i2p) are also available.

These (unofficial) binaries are signed by I2P [team member](https://geti2p.net/en/about/team) kytv ([[0x5BF72F42D0952C5A|kytv-GPG-key]]), fingerprint: `BD12 65FD 4954 C40A EBCB  F5D7 5BF7 2F42 D095 2C5A`. Unlike my binaries for 0.1.0, these binaries are stripped.

**Note**: `i2pd` will attempt to download a hosts.txt file within the I2P
network and for various reasons this process can take some time. You can speed
this process up by downloading the
[hosts.txt](https://github.com/i2p/i2p.i2p/blob/master/installer/resources/hosts.txt)
file yourself and saving it to `~/.i2pd` before starting i2pd.

SHA256 checksums
----------------

	135f077f1681a76e57bac15ae56f715e5a2804a8f74a826cc2aaf204c3a446d7 *i2pd-0.6.0_amd64.tar.xz
	a6b1a6200af9f973f73deeeb97ebe5ee45ddcbd632f68466177a25ba323b9d1c *i2pd-0.6.0_i386.tar.xz
	fb6bdad79048fdec4ae0147ccc52801fb34a7dd054e34c7362b32d0560959efa *i2pd-0.6.0_RaPi.tar.xz
	1837eee6eab6d855ef10acc228be59afda61e40f88e6462ac232eb46354f0334 *setup_i2pd_v0.6.0.exe
