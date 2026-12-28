# Maintainer: Ayush Kumar Gupta <gt-ayush@outlook.com>
pkgname=blackarts-branding
pkgver=$(date +"%Y%m%d")
pkgrel=1
pkgdesc="Blackarts branding collection"
arch=('any')
url="https://github.com/gt-ayush/blackarts-branding"
license=('GPL3')
source=()
sha256sums=()

package() {
    install -dm755 "${pkgdir}/etc"
    cp -r "$startdir/blackarts-branding-base/etc"/* "${pkgdir}/etc/"
}
