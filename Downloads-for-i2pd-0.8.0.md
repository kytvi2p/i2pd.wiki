**Note**: Unless you want to report a problem with the binaries themselves,
bugs should be reported on the [Privacy Solutions Bug
Tracker](https://track.privacysolutions.no/). You _can_ report them to me but
chances that I'll be able to help are slim to none.

Windows
-------

* [i2pd 0.8.0 (x86/x64)](https://github.com/kytvi2p/i2pd/releases/download/0.8.0/setup_i2pd_v0.8.0.exe) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.8.0/setup_i2pd_v0.8.0.exe.sig)

The installer for Windows includes both x64 and x86 binaries. On x64 systems
the x64 binary will be installed; on x86 systems the x86 binary will be
installed.

Linux
-----

* [i2pd 0.8.0 (x64)](https://github.com/kytvi2p/i2pd/releases/download/0.8.0/i2pd-0.8.0_amd64.tar.xz) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.8.0/i2pd-0.8.0_amd64.tar.xz.sig)
* [i2pd 0.8.0 (x86)](https://github.com/kytvi2p/i2pd/releases/download/0.8.0/i2pd-0.8.0_i386.tar.xz) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.8.0/i2pd-0.8.0_i386.tar.xz.sig)
* [i2pd 0.8.0 (armv6 armhf (RaPi))](https://github.com/kytvi2p/i2pd/releases/download/0.8.0/i2pd-0.8.0_RaPi.tar.xz) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.8.0/i2pd-0.8.0_RaPi.tar.xz.sig)
* [i2pd 0.8.0 (source code)](https://github.com/kytvi2p/i2pd/archive/0.8.0.tar.gz)

Packages for [Debian](http://deb.i2p2.no) and [Ubuntu](https://launchpad.net/~i2p-maintainers/+archive/ubuntu/i2p) are also available.

These binaries are signed by I2P [team member](https://geti2p.net/en/about/team) kytv ([[0x5BF72F42D0952C5A|kytv-GPG-key]]), fingerprint: `BD12 65FD 4954 C40A EBCB  F5D7 5BF7 2F42 D095 2C5A`.

**Note**: `i2pd` will attempt to download a hosts.txt file within the I2P
network and for various reasons this process can take some time. You can speed
this process up by downloading the
[hosts.txt](https://github.com/i2p/i2p.i2p/blob/master/installer/resources/hosts.txt)
file yourself and saving it to `~/.i2pd` before starting i2pd.

SHA256 checksums
----------------

	c77ac1e0c1686e27ef16ec24da387a623c09531e42d935f6c072b893efcc1df5 *i2pd-0.8.0_amd64.tar.xz
	02b23102339705a73d2df1ae953c7e311b0660905b13f4edbd18e2852892b5dd *i2pd-0.8.0_i386.tar.xz
	e16522b984c05f294cbe9b9601ddc2ead04b5f6d660b06f5d1b76ec96685ae7d *i2pd-0.8.0_RaPi.tar.xz
	35533411fa95d4dedf0e3355be495ed4722710350463321bfb0523ca3984a093 *setup_i2pd_v0.8.0.exe
