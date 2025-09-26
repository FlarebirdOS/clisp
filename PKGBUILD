pkgname=clisp
pkgver=2.49.95
pkgrel=1
pkgdesc="ANSI Common Lisp interpreter, compiler and debugger"
arch=('x86_64')
url="https://clisp.sourceforge.io"
license=('GPL-2.0-only')
depends=(
    'ffcall'
    'glibc'
    'libsigsegv'
    'libunistring'
    'ncurses'
    'readline'
)
makedepends=('git')
options=(
    '!emptydirs'
    '!makeflags'
)
source=(git+https://gitlab.com/gnu-clisp/clisp#commit=afa64df1c2bd92175159e8065117ec7286c65522
    clisp-fix-build-with-gcc-15.1.patch)
sha256sums=(3bfee1e6051701088a539e8fc45963dc61afe90aac997a1dbb91c89bc79f0623
    c94f2727bd81a02d8824eb770c3e236c5a32a59c258f6f0899f693faf4adabee)

prepare() {
    cd ${pkgname}

    patch -Np1 -i ${srcdir}/clisp-fix-build-with-gcc-15.1.patch
}

build() {
    cd ${pkgname}

    local configure_args=(
        --with-readline
        --with-ffcall
        --with-threads=POSIX_THREADS
        src
        ${configure_options}
    )

    local configure_args_src=(
        --with-readline
        --with-ffcall
        --with-dynamic-ffi
        ${configure_options}
    )

    CFLAGS+=" -ffat-lto-objects"

    ./configure "${configure_args[@]}"

    make

    (
        cd src

        ./makemake "${configure_args_src[@]}" > Makefile

        make
    )
}

package() {
    cd ${pkgname}/src

    make DESTDIR=${pkgdir} install
}
