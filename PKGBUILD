pkgname=libxxf86vm
pkgver=1.1.6
pkgrel=1
pkgdesc="X11 XFree86 video mode extension library"
arch=('x86_64')
url="https://xorg.freedesktop.org/"
license=('X11-distribute-modifications-variant')
depends=(
    'glibc'
    'libx11'
    'libxext'
    'xorgproto'
)
source=(https://www.x.org/pub/individual/lib/libXxf86vm-${pkgver}.tar.xz)
sha256sums=(96af414c73ce1d5449ad04be7f9f27fa8330f844b6dda843ef22e3e1befb3ee3)

build() {
    cd libXxf86vm-${pkgver}

    local configure_args=(
        --sysconfdir=/etc
        --localstatedir=/var
        --disable-static
        --docdir=/usr/share/doc/libXxf86vm-${pkgver}
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd libXxf86vm-${pkgver}

    make DESTDIR=${pkgdir} install
}

