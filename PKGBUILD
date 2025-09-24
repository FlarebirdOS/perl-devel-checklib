pkgname=perl-devel-checklib
pkgver=1.16
pkgrel=1
pkgdesc="Module to check if other perl modules are installed"
arch=('x86_64')
url="https://search.cpan.org/dist/Devel-CheckLib"
license=('GPL-1.0-or-later OR Artistic-1.0-Perl')
depends=('perl')
makedepends=('perl-capture-tiny')
options=('!emptydirs')
source=(https://search.cpan.org/CPAN/authors/id/M/MA/MATTN/Devel-CheckLib-${pkgver}.tar.gz)
sha256sums=(869d38c258e646dcef676609f0dd7ca90f085f56cf6fd7001b019a5d5b831fca)

build() {
    cd Devel-CheckLib-${pkgver}

    perl Makefile.PL

    make
}

package() {
    cd Devel-CheckLib-${pkgver}

    make DESTDIR=${pkgdir} install
}

