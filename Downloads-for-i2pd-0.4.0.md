Perhaps these will be of use until official binaries are made available.

**Note**: Unless you want to report a problem with the binaries themselves,
bugs should be reported on the [Privacy Solutions Bug
Tracker](https://track.privacysolutions.no/). You _can_ report them to me but
chances that I'll be able to help are slim to none.

(*I'm just compiling these unofficial binaries to make it easier for users to
try this software; I am not a member of the PS organization at this time.*)

Windows
-------

* [i2pd 0.4.0 (x86/x64)](https://github.com/kytvi2p/i2pd/releases/download/0.4.0/setup_i2pd_v0.4.0.exe) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.4.0/setup_i2pd_v0.4.0.exe.sig)

The installer for Windows includes both x64 and x86 binaries. On x64 systems
the x64 binary will be installed; on x86 systems the x86 binary will be
installed.

Linux
-----

* [i2pd 0.4.0 (x64)](https://github.com/kytvi2p/i2pd/releases/download/0.4.0/i2pd-0.4.0_amd64.tar.xz) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.4.0/i2pd-0.4.0_amd64.tar.xz.sig)
* [i2pd 0.4.0 (x86)](https://github.com/kytvi2p/i2pd/releases/download/0.4.0/i2pd-0.4.0_i386.tar.xz) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.4.0/i2pd-0.4.0_i386.tar.xz.sig)
* [i2pd 0.4.0 (ppc)](https://github.com/kytvi2p/i2pd/releases/download/0.4.0/i2pd-0.4.0_ppc.tar.xz) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.4.0/i2pd-0.4.0_ppc.tar.xz.sig)
* [i2pd 0.4.0 (armv6 armhf (RaPi))](https://github.com/kytvi2p/i2pd/releases/download/0.4.0/i2pd-0.4.0_RaPi.tar.xz) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.4.0/i2pd-0.4.0_RaPi.tar.xz.sig)
* [i2pd 0.4.0 (source code)](https://github.com/kytvi2p/i2pd/archive/0.4.0.tar.gz)

Packages for [Debian](http://deb.i2p2.no) and [Ubuntu](https://launchpad.net/~i2p-maintainers/+archive/ubuntu/i2p) are also available.

These (unofficial) binaries are signed by I2P [team member](https://geti2p.net/en/about/team) kytv ([[0x5BF72F42D0952C5A|kytv-GPG-key]]), fingerprint: `BD12 65FD 4954 C40A EBCB  F5D7 5BF7 2F42 D095 2C5A`. Unlike my binaries for 0.1.0, these binaries are stripped.

**Note**: `i2pd` will attempt to download a hosts.txt file within the I2P
network and for various reasons this process can take some time. You can speed
this process up by downloading the
[hosts.txt](https://github.com/i2p/i2p.i2p/blob/master/installer/resources/hosts.txt)
file yourself and saving it to `~/.i2pd` before starting i2pd.

SHA256 checksums
----------------

	2f82c940abafc623b51c1199222a334d2bb54a67f1f07d404d4ec73f6fcbac73 *i2pd-0.4.0_amd64.tar.xz
	81f7f514fef8fa69a2a6732137b77a9df02f1a0978d20bb9ae97e2e101be61d9 *i2pd-0.4.0_i386.tar.xz
	ae1754cbe89671933ac1db31356b4ac62d60919b290278a74fff00c5e9ae402c *i2pd-0.4.0_ppc.tar.xz
	d9ccaac58e5d98da7f88fcbf0ddc5a1c3075336e4738f74f06d547cfee8bac02 *i2pd-0.4.0_RaPi.tar.xz
	519defce4e466c3f11896f0b1c37308f951bf2eff8efaf97f42bf0cf14f993c5 *setup_i2pd_v0.4.0.exe
