# Maintainer: Ayush Kumar Gupta <gt-ayush@outlook.com>

pkgbase=blackarts-branding
pkgname=($pkgbase-base $pkgbase-system $pkgbase-community $pkgbase-internet $pkgbase-office)
pkgver=$(date +"%Y%m%d")
pkgrel=1
pkgdesc="Blackarts branding collection"
arch=('any')
groups=($pkgbase 'blackarts-branding')
url="https://github.com/gt-ayush/blackarts-branding.git"
license=('GPL3')
source=("git+${url}.git")
sha256sums=('SKIP')

prepare() {
    cd $pkgbase
    git checkout master
}
 
package_blackarts-branding-base() {
pkgdesc="Blackarts default settings for base and ISOs"
    cd "$pkgbase/$pkgname"
    install -dm755 $pkgdir/etc
    cp -r etc/* $pkgdir/etc
}

package_blackarts-branding-system() {
pkgdesc="Blackarts default settings for base and minimal ISOs"
    depends=('graphicsmagick' 'fortune-mod')
    cd "$pkgbase/$pkgname"
    install -dm755 $pkgdir/etc
    install -dm755 $pkgdir/usr/share
    cp -r etc/* $pkgdir/etc
    cp -r usr/share/* $pkgdir/usr/share
}

package_blackarts-branding-community() {
pkgdesc="Blackarts default user settings and application presets for community ISOs"
depends=('blackarts-dark-theme')
    cd "$pkgbase/$pkgname"
    install -dm755 $pkgdir/etc
    install -dm755 $pkgdir/usr/share
    cp -r etc/* $pkgdir/etc
    cp -r usr/share/* $pkgdir/usr/share
}

package_blackarts-branding-office() {
pkgdesc="Blackarts LibreOffice presets for community ISOs"
optdepends=('libreoffice-still' 'libreoffice-fresh')
    cd "$pkgbase/$pkgname"
    install -dm755 $pkgdir/etc
    cp -r etc/* $pkgdir/etc
}

package_blackarts-branding-internet() {
pkgdesc="Blackarts browser and IRC clients presets for community ISOs"
    cd "$pkgbase/$pkgname"
    install -dm755 $pkgdir/etc
    install -dm755 $pkgdir/usr/lib
    cp -r etc/* $pkgdir/etc
    cp -r usr/lib/* $pkgdir/usr/lib
}
