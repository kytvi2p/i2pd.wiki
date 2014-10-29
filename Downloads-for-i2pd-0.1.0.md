Perhaps these will tide you over until official binaries are made available:

Windows
-------

Windows binaries are not available at this time.

Linux
-----

* [i2pd 0.1.0 (x64)](https://github.com/kytvi2p/i2pd/releases/download/0.1.0/i2pd-0.1.0_amd64.tar.xz) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.1.0/i2pd-0.1.0_amd64.tar.xz.asc)
* [i2pd 0.1.0 (x86)](https://github.com/kytvi2p/i2pd/releases/download/0.1.0/i2pd-0.1.0_i386.tar.xz) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.1.0/i2pd-0.1.0_i386.tar.xz.asc)
* [i2pd 0.1.0 (armv6 armhf (RaPi))](https://github.com/kytvi2p/i2pd/releases/download/0.1.0/i2pd-0.1.0-RaspberryPi.tar.xz) [\[GPG signature\]](https://github.com/kytvi2p/i2pd/releases/download/0.1.0/i2pd-0.1.0-RaspberryPi.tar.xz.asc)
* [i2pd 0.1.0 (source code)](https://github.com/kytvi2p/i2pd/archive/0.1.0.tar.gz)

Packages for [Debian](http://deb.i2p2.no) and [Ubuntu](https://launchpad.net/~i2p-maintainers/+archive/ubuntu/i2p) are also available.

These (unofficial) binaries are signed by I2P [team member](https://geti2p.net/en/about/team) kytv ([[0x5BF72F42D0952C5A|kytv-GPG-key]]), fingerprint: `BD12 65FD 4954 C40A EBCB  F5D7 5BF7 2F42 D095 2C5A` The resultant binaries are large because they are unstripped and contain debugging symbols. You can strip the binaries yourself after extracting the tarball with the command `strip --strip-unneeded i2p`.

The binaries for the Raspberry Pi are already stripped.

**Note**: `i2pd` will attempt to download a hosts.txt file within the I2P network and for various reasons this process can take some time. You can speed this process up by downloading the [hosts.txt](https://github.com/i2p/i2p.i2p/blob/master/installer/resources/hosts.txt) file yourself and saving it to `~/.i2pd` before starting i2pd.



