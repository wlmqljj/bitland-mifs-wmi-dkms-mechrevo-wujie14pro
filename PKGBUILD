# Maintainer: wlmqljj <https://github.com/wlmqljj>
pkgname=bitland-mifs-wmi-wujie14pro-dkms
_pkgname=bitland-mifs-wmi
pkgver=1.0
pkgrel=2
pkgdesc="Patched Bitland MIFS WMI DKMS module with Mechrevo WuJie14 Pro profile/fan quirks"
arch=('x86_64')
url="https://github.com/torvalds/linux"
license=('GPL2')
depends=('dkms' 'clang' 'lld')
install="${pkgname}.install"
source=("bitland-mifs-wmi.c"
        "Makefile"
        "dkms.conf"
        "bitland-mifs-wmi.conf"
        "bitland-mifs-wmi.modprobe.conf"
        "${pkgname}.install")
md5sums=('SKIP' 'SKIP' 'SKIP' 'SKIP' 'SKIP' 'SKIP')

package() {
    local destdir="${pkgdir}/usr/src/${_pkgname}-${pkgver}"

    install -d "${destdir}"
    install -m644 bitland-mifs-wmi.c "${destdir}/"
    install -m644 Makefile "${destdir}/"
    install -m644 dkms.conf "${destdir}/"

    install -Dm644 bitland-mifs-wmi.conf \
        "${pkgdir}/usr/lib/modules-load.d/bitland-mifs-wmi.conf"

    install -Dm644 bitland-mifs-wmi.modprobe.conf \
        "${pkgdir}/usr/lib/modprobe.d/bitland-mifs-wmi.conf"
}
