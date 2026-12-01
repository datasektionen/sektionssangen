pkgname="sektionssangen"
pkgver="1.0.0"
pkgrel="1"
pkgdesc="Konglig Datasektionens sektionssång - now executable!"
url="https://github.com/datasektionen/$pkgname.git"
arch=("x86_64")
depends=("glibc")
makedepends=("patchelf")
license=("MIT")
source=(
    "song.sim"
    "https://ftp.gnu.org/gnu/cim/cim-5.1.tar.gz"
)
sha256sums=(
    "SKIP"
    "b90717b66ec400503bdd69e537e8b7f3e8a9d106c3ba9a08a04ae57369a069a9"
)

prepare() {
    find ./cim-5.1 -type f -name "*.c" -exec sed -i 's|#include "../../lib/cim.h"|#include "../lib/cim.h"|' {} \;
}

build() {
    pushd cim-5.1
    ./configure --prefix="$srcdir/cim"
    CFLAGS+=" -std=c89"
    make CFLAGS="$CFLAGS"
    make install
    popd
    ./cim/bin/cim -o sektionssången song.sim
    patchelf --set-rpath "/usr/lib/$pkgname" sektionssången
}

package() {
    mkdir -p $pkgdir/usr/bin
    install sektionssången "$pkgdir/usr/bin"
    mkdir -p "$pkgdir/usr/lib/$pkgname"
    cp ./cim/lib/libcim.so.5 "$pkgdir/usr/lib/$pkgname"
}
