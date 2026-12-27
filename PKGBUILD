# Maintainer: ArchLatam <https://github.com/archlatam>

pkgname=sourcecorearch-mirrorlist
pkgver=1
pkgrel=2
pkgdesc='Lista de servidores de core_repo'
arch=('any')
url='https://github.com/archlatam/sourcecorearch-mirrorlist'
license=('GPL-3.0-or-later')
backup=('etc/pacman.d/sourcecorearch-mirrorlist')

package() {
  install -d "$pkgdir/etc/pacman.d"
  echo 'Server = https://repo.sourcecorearch.dpdns.org/core_repo/$arch' \
    > "$pkgdir/etc/pacman.d/sourcecorearch-mirrorlist"
}
