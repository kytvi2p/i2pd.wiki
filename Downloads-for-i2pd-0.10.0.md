**Note**: Unless you want to report a problem with the binaries themselves,
bugs should be reported on the main repository's [issue tracker](https://github.com/PurpleI2P/i2pd/issues)
You _can_ try to report them to me but chances that I'll be able to help are slim to none.

Windows
-------

* [i2pd 0.10.0 (x86/x64)](https://github.com/kytvi2p/i2pd/releases/download/0.10.0/setup_i2pd_v0.10.0.exe) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.10.0/setup_i2pd_v0.10.0.exe.sig)

The installer for Windows includes both x64 and x86 binaries. On x64 systems
the x64 binary will be installed; on x86 systems the x86 binary will be
installed.

Linux
-----

* [i2pd 0.10.0 (x64)](https://github.com/kytvi2p/i2pd/releases/download/0.10.0/i2pd-0.10.0_amd64.tar.xz) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.10.0/i2pd-0.10.0_amd64.tar.xz.sig)
* [i2pd 0.10.0 (x86)](https://github.com/kytvi2p/i2pd/releases/download/0.10.0/i2pd-0.10.0_i386.tar.xz) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.10.0/i2pd-0.10.0_i386.tar.xz.sig)
* [i2pd 0.10.0 (armv6 armhf (RaPi))](https://github.com/kytvi2p/i2pd/releases/download/0.10.0/i2pd-0.10.0_RaPi.tar.xz) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.10.0/i2pd-0.10.0_RaPi.tar.xz.sig)
* [i2pd 0.10.0 (source code)](https://github.com/kytvi2p/i2pd/archive/0.10.0.tar.gz)

Packages for [Debian](http://deb.i2p2.no) and [Ubuntu](https://launchpad.net/~i2p-maintainers/+archive/ubuntu/i2p) are also available.

These binaries are signed by I2P [team member](https://geti2p.net/en/about/team) kytv ([[0x5BF72F42D0952C5A|kytv-GPG-key]]), fingerprint: `BD12 65FD 4954 C40A EBCB  F5D7 5BF7 2F42 D095 2C5A`.

**Note**: `i2pd` will attempt to download a hosts.txt file within the I2P
network and for various reasons this process can take some time. You can speed
this process up by downloading the
[hosts.txt](https://github.com/i2p/i2p.i2p/blob/master/installer/resources/hosts.txt)
file yourself and saving it to `~/.i2pd` before starting i2pd.

SHA256 checksums
----------------

	86b79350e664805bcc951b64eecb0fd3dd8692ada1710f2227ec7225afd9b1bd *i2pd-0.10.0_amd64.tar.xz
	0a7d5bb17f963843eeda9932242542cf2344c05b462fe3892cc45da9c693dfb8 *i2pd-0.10.0_i386.tar.xz
	b65bd0bb063d794a2fd2cb13421974193e8b7f36aca6ec679828bcc5d3ddabc7 *i2pd-0.10.0_RaPi.tar.xz
	022eab613aa3196739d1690f3b8b6c5fbf60012a70fe0487cacccbc58b6dba87 *setup_i2pd_v0.10.0.exe

