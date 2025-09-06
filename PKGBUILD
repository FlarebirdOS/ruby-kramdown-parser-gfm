pkgname=ruby-kramdown-parser-gfm
pkgver=1.1.0
pkgrel=1
pkgdesc="A kramdown parser that converts GitHub Flavoured Markdown to HTML"
arch=('x86_64')
url="https://github.com/kramdown/parser-gfm"
license=('MIT')
depends=('ruby' 'ruby-kramdown')
options=('!emptydirs')
source=(https://github.com/kramdown/parser-gfm/archive/REL_${pkgver//./_}/parser-gfm-REL_${pkgver//./_}.tar.gz
    bb3a2b2572b3b5a290465c0d6976f0e02628b207.patch)
sha256sums=(503fd53d32185b5f87d08700975bc2dfc356f184d070659d3e562ebaa6877bfd
    549b6eefa3f982bad6578d5808b7be6f33bbcd310000576b7dd0eab831769b64)

prepare() {
    cd parser-gfm-REL_${pkgver//./_}

    patch -Np1 -i ${srcdir}/bb3a2b2572b3b5a290465c0d6976f0e02628b207.patch
}

build() {
    cd parser-gfm-REL_${pkgver//./_}

    rake gem
}

package() {
    cd parser-gfm-REL_${pkgver//./_}

    local _gemdir="$(gem env gemdir)"

    gem install                             \
        --local                             \
        --verbose                           \
        --ignore-dependencies               \
        --no-user-install                   \
        --install-dir ${pkgdir}/${_gemdir}  \
        --bindir ${pkgdir}/usr/bin          \
        pkg/${pkgname#*-}-${pkgver}.gem

    # delete cache
    rm -rf ${pkgdir}/${_gemdir}/cache
}
