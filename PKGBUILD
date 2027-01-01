# Maintainer: ArchLatam <https://github.com/archlatam>

pkgname=sourcecorearch-mirrorlist
pkgver=1
pkgrel=7
pkgdesc='Lista de servidores de core_repo'
arch=('any')
url='https://github.com/archlatam/sourcecorearch-mirrorlist'
license=('GPL-3.0-or-later')
backup=('etc/pacman.d/sourcecorearch-mirrorlist')

package() {
  install -d "$pkgdir/etc/pacman.d"
  printf '%s\n' \
    'Server = https://sourcecorearch.github.io/al-repo/$arch' \
    'Server = https://pub-04b3c5b42a064156917ed392b1f1d587.r2.dev/core_repo/$arch' \
    'Server = https://repo.sourcecorearch.dpdns.org/core_repo/$arch' \
    > "$pkgdir/etc/pacman.d/sourcecorearch-mirrorlist"
}
