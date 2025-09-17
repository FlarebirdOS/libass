pkgname=libass
pkgver=0.17.4
pkgrel=1
pkgdesc="A portable library for SSA/ASS subtitles rendering"
arch=('x86_64')
url="https://github.com/libass/libass"
license=('MIT')
depends=(
    'fontconfig'
    'freetype2'
    'fribidi'
    'glibc'
    'harfbuzz'
)
makedepends=('nasm')
source=(https://github.com/libass/libass/releases/download/${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(78f1179b838d025e9c26e8fef33f8092f65611444ffa1bfc0cfac6a33511a05a)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        --enable-fontconfig
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}