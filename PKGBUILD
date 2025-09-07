pkgname=xcb-util
pkgver=0.4.1
pkgrel=1
pkgdesc="Utility libraries for XC Binding"
arch=('x86_64')
url="https://xcb.freedesktop.org"
license=('X11-distribute-modifications-variant')
depends=(
    'libxcb'
    'glibc'
)
makedepends=(
    'gperf'
    'xorg-util-macros'
    'xorgproto'
)
source=(https://xcb.freedesktop.org/dist/${pkgname}-${pkgver}.tar.xz)
sha256sums=(5abe3bbbd8e54f0fa3ec945291b7e8fa8cfd3cccc43718f8758430f94126e512)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}

