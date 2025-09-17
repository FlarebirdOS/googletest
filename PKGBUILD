pkgname=googletest
pkgver=1.17.0
pkgrel=1
pkgdesc="Google Test - C++ testing utility"
arch=('x86_64')
url="https://github.com/google/googletest"
license=('BSD-3-Clause')
depends=(
    'gcc-libs'
    'glibc'
)
makedepends=(
    'cmake'
    'python'
)
source=(https://github.com/google/googletest/releases/download/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(65fab701d9829d38cb77c14acdc431d2108bfdbf8979e40eb8ae567edf10b27c)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D BUILD_SHARED_LIBS=ON 
        -D gtest_build_tests=ON 
        -D GOOGLETEST_VERSION=${pkgver}
        -W no-dev 
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
