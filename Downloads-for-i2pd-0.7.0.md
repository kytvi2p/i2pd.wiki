**Note**: Unless you want to report a problem with the binaries themselves,
bugs should be reported on the [Privacy Solutions Bug
Tracker](https://track.privacysolutions.no/). You _can_ report them to me but
chances that I'll be able to help are slim to none.

(*I'm just compiling these unofficial binaries to make it easier for users to
try this software; I am not a member of the PS organization at this time.*)

Windows
-------

* [i2pd 0.7.0 (x86/x64)](https://github.com/kytvi2p/i2pd/releases/download/0.7.0/setup_i2pd_v0.7.0.exe) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.7.0/setup_i2pd_v0.7.0.exe.sig)

The installer for Windows includes both x64 and x86 binaries. On x64 systems
the x64 binary will be installed; on x86 systems the x86 binary will be
installed.

Linux
-----

* [i2pd 0.7.0 (x64)](https://github.com/kytvi2p/i2pd/releases/download/0.7.0/i2pd-0.7.0_amd64.tar.xz) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.7.0/i2pd-0.7.0_amd64.tar.xz.sig)
* [i2pd 0.7.0 (x86)](https://github.com/kytvi2p/i2pd/releases/download/0.7.0/i2pd-0.7.0_i386.tar.xz) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.7.0/i2pd-0.7.0_i386.tar.xz.sig)
* [i2pd 0.7.0 (armv6 armhf (RaPi))](https://github.com/kytvi2p/i2pd/releases/download/0.7.0/i2pd-0.7.0_RaPi.tar.xz) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.7.0/i2pd-0.7.0_RaPi.tar.xz.sig)
* [i2pd 0.7.0 (source code)](https://github.com/kytvi2p/i2pd/archive/0.7.0.tar.gz)

Packages for [Debian](http://deb.i2p2.no) and [Ubuntu](https://launchpad.net/~i2p-maintainers/+archive/ubuntu/i2p) are also available.

These binaries are signed by I2P [team member](https://geti2p.net/en/about/team) kytv ([[0x5BF72F42D0952C5A|kytv-GPG-key]]), fingerprint: `BD12 65FD 4954 C40A EBCB  F5D7 5BF7 2F42 D095 2C5A`.

**Note**: `i2pd` will attempt to download a hosts.txt file within the I2P
network and for various reasons this process can take some time. You can speed
this process up by downloading the
[hosts.txt](https://github.com/i2p/i2p.i2p/blob/master/installer/resources/hosts.txt)
file yourself and saving it to `~/.i2pd` before starting i2pd.

SHA256 checksums
----------------

	b1bb9f215191acadf6ac47c1be0e61d59c045daef47347d9842fa3951604bb47 *i2pd-0.7.0_amd64.tar.xz
	bf4bd122113b4ef3744da5498f2fa6fcc92eec2e699aadb63b9c87f621e5a743 *i2pd-0.7.0_i386.tar.xz
	98d5c85da244dab0d98f1f20fe69abcd2f7f4d9f6d012dac25ca92307cc09fa6 *i2pd-0.7.0_RaPi.tar.xz
	b3c025e00e94bfeb2bd3ac2f89df0d3dea10d43d39532719939414a70a1145a4 *setup_i2pd_v0.7.0.exe
