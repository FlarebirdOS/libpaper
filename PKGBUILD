pkgname=libpaper
pkgver=2.2.6
pkgrel=1
pkgdesc="Library for handling paper characteristics"
arch=('x86_64')
url="https://github.com/rrthomas/libpaper"
license=(
    'LGPL-2.1-or-later'
    'LicenseRef-Public-Domain'
    'GPL-3.0-or-later'
    'LGPL-2.0-or-later'
    'FSFAP'
    'MIT'
)
depends=('glibc')
backup=(etc/papersize)
source=(https://github.com/rrthomas/libpaper/releases/download/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(500d39dc58768ee09688738c8b5bfe07640ba2fd6c25a6dc78810eb69c719e93)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --sysconfdir=/etc
        --disable-static
        --docdir=/usr/share/doc/${pkgname}-${pkgver}
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install

    install -vdm755 ${pkgdir}/etc/libpaper.d

    # add systemwide default papersize read by many office applications
    echo '# Simply write the paper name. See man 1 paper and "paper --no-size --all" for possible values' > ${pkgdir}/etc/papersize
}