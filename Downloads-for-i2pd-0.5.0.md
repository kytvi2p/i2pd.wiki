Perhaps these will be of use until official binaries are made available.

**Note**: Unless you want to report a problem with the binaries themselves,
bugs should be reported on the [Privacy Solutions Bug
Tracker](https://track.privacysolutions.no/). You _can_ report them to me but
chances that I'll be able to help are slim to none.

(*I'm just compiling these unofficial binaries to make it easier for users to
try this software; I am not a member of the PS organization at this time.*)

Windows
-------

* [i2pd 0.5.0 (x86/x64)](https://github.com/kytvi2p/i2pd/releases/download/0.5.0/setup_i2pd_v0.5.0.exe) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.5.0/setup_i2pd_v0.5.0.exe.sig)

The installer for Windows includes both x64 and x86 binaries. On x64 systems
the x64 binary will be installed; on x86 systems the x86 binary will be
installed.

Linux
-----

* [i2pd 0.5.0 (x64)](https://github.com/kytvi2p/i2pd/releases/download/0.5.0/i2pd-0.5.0_amd64.tar.xz) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.5.0/i2pd-0.5.0_amd64.tar.xz.sig)
* [i2pd 0.5.0 (x86)](https://github.com/kytvi2p/i2pd/releases/download/0.5.0/i2pd-0.5.0_i386.tar.xz) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.5.0/i2pd-0.5.0_i386.tar.xz.sig)
* [i2pd 0.5.0 (ppc)](https://github.com/kytvi2p/i2pd/releases/download/0.5.0/i2pd-0.5.0_ppc.tar.xz) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.5.0/i2pd-0.5.0_ppc.tar.xz.sig)
* [i2pd 0.5.0 (armv6 armhf (RaPi))](https://github.com/kytvi2p/i2pd/releases/download/0.5.0/i2pd-0.5.0_RaPi.tar.xz) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.5.0/i2pd-0.5.0_RaPi.tar.xz.sig)
* [i2pd 0.5.0 (source code)](https://github.com/kytvi2p/i2pd/archive/0.5.0.tar.gz)

Packages for [Debian](http://deb.i2p2.no) and [Ubuntu](https://launchpad.net/~i2p-maintainers/+archive/ubuntu/i2p) are also available.

These (unofficial) binaries are signed by I2P [team member](https://geti2p.net/en/about/team) kytv ([[0x5BF72F42D0952C5A|kytv-GPG-key]]), fingerprint: `BD12 65FD 4954 C40A EBCB  F5D7 5BF7 2F42 D095 2C5A`. Unlike my binaries for 0.1.0, these binaries are stripped.

**Note**: `i2pd` will attempt to download a hosts.txt file within the I2P
network and for various reasons this process can take some time. You can speed
this process up by downloading the
[hosts.txt](https://github.com/i2p/i2p.i2p/blob/master/installer/resources/hosts.txt)
file yourself and saving it to `~/.i2pd` before starting i2pd.

SHA256 checksums
----------------

	e75ecf50a58cbc64fb7d711d7ac45b4591636e2df007dfc399b65e947cbae5d2 *i2pd-0.5.0_amd64.tar.xz
	7be951b34e547373b3ea15cf31e1a7837702ff6eda57e3123629d6a3b6854061 *i2pd-0.5.0_i386.tar.xz
	e01209501fe015ccab72f0d8c46d11b2b5bc3420e65d37c23330a97fa7090da1 *i2pd-0.5.0_ppc.tar.xz
	7d54dd4e26ae2ea6f889e7d90debbc85d0d0d5f137d5b67d8aacfa90acdc3cdf *i2pd-0.5.0_RaPi.tar.xz
	ad447f7e2f9378548afea70d1fc3c1c6b6177201a614c0700d15dc110bae732a *setup_i2pd_v0.5.0.exe


