pkgname=python-markdown-it-py
pkgver=4.0.0
pkgrel=1
pkgdesc="Python port of markdown-it. Markdown parsing, done right!"
arch=('x86_64')
url="https://github.com/executablebooks/markdown-it-py"
license=('MIT')
depends=('python-mdurl')
makedepends=(
    'python-build'
    'python-flit-core'
    'python-installer'
)
source=(https://github.com/executablebooks/markdown-it-py/archive/v${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(c562899de418498f223f0c48b3d462319a64493bd3b2758e1a76f11ad8f0ae15)

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
