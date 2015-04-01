**Note**: Unless you want to report a problem with the binaries themselves,
bugs should be reported on the [Privacy Solutions Bug
Tracker](https://track.privacysolutions.no/). You _can_ report them to me but
chances that I'll be able to help are slim to none.

Windows
-------

* [i2pd 0.9.0 (x86/x64)](https://github.com/kytvi2p/i2pd/releases/download/0.9.0/setup_i2pd_v0.9.0.exe) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.9.0/setup_i2pd_v0.9.0.exe.sig)

The installer for Windows includes both x64 and x86 binaries. On x64 systems
the x64 binary will be installed; on x86 systems the x86 binary will be
installed.

Linux
-----

* [i2pd 0.9.0 (x64)](https://github.com/kytvi2p/i2pd/releases/download/0.9.0/i2pd-0.9.0_amd64.tar.xz) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.9.0/i2pd-0.9.0_amd64.tar.xz.sig)
* [i2pd 0.9.0 (x86)](https://github.com/kytvi2p/i2pd/releases/download/0.9.0/i2pd-0.9.0_i386.tar.xz) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.9.0/i2pd-0.9.0_i386.tar.xz.sig)
* [i2pd 0.9.0 (armv6 armhf (RaPi))](https://github.com/kytvi2p/i2pd/releases/download/0.9.0/i2pd-0.9.0_RaPi.tar.xz) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.9.0/i2pd-0.9.0_RaPi.tar.xz.sig)
* [i2pd 0.9.0 (source code)](https://github.com/kytvi2p/i2pd/archive/0.9.0.tar.gz)

Packages for [Debian](http://deb.i2p2.no) and [Ubuntu](https://launchpad.net/~i2p-maintainers/+archive/ubuntu/i2p) are also available.

These binaries are signed by I2P [team member](https://geti2p.net/en/about/team) kytv ([[0x5BF72F42D0952C5A|kytv-GPG-key]]), fingerprint: `BD12 65FD 4954 C40A EBCB  F5D7 5BF7 2F42 D095 2C5A`.

**Note**: `i2pd` will attempt to download a hosts.txt file within the I2P
network and for various reasons this process can take some time. You can speed
this process up by downloading the
[hosts.txt](https://github.com/i2p/i2p.i2p/blob/master/installer/resources/hosts.txt)
file yourself and saving it to `~/.i2pd` before starting i2pd.

SHA256 checksums
----------------

	37fa468128658d390b70b3c0237e062bc780e51d41c9514859ccc60cec6283a3 *i2pd-0.9.0_amd64.tar.xz
	e7441a48022c62a09e4f08ac4a68eafdb531ac3b4a65a99252b8db94114f8664 *i2pd-0.9.0_i386.tar.xz
	24934d0d026856d4d9def1a169ae6398755939dc1544751b21d6a3ae136788e1 *i2pd-0.9.0_RaPi.tar.xz
	d0e99861053a380bd43d4ef991b4585157bc83d67b264bb51aa3571223f6a7a6 *setup_i2pd_v0.9.0.exe
