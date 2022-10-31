### Fix download issues on legacy macOS

Older versions of macOS will have problems downloading from many places so we need a way to workaround this.\
This working around is from Ken (a member of Macports)

## This requirements;
- Xcode Command Line Tools
- Macports installation

```
port install git
git clone --depth 1 --branch v2.8.0 https://github.com/macports/macports-base.git
cd macports-base
export PATH=/bin:/sbin:/usr/bin:/usr/sbin
export MP_PREFIX=/opt/bootstrap
./configure --prefix=$MP_PREFIX --with-applications-dir=$MP_PREFIX/Applications --without-startupitems
make
sudo make install
sudo /opt/bootstrap/bin/port -v selfupdate
sudo /opt/bootstrap/bin/port install curl
git clean -fx
./configure --with-curlprefix=/opt/bootstrap
make
sudo make install
```

## Updating `bootstrap`

Occasionally this `bootstrap` macports should be updated.
```
sudo /opt/bootstrap/bin/port -v selfupdate
sudo /opt/bootstrap/bin/port upgrade outdated
```

Once a new version of macports is released run the above steps again as macports upgrades won't `--with-curlprefix`