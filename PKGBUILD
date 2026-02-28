# Maintainer: Xilin Wu <sophon@radxa.com>
# Upstream: Qualcomm CHI-CDK prebuilt for Kodiak (QCM6490)

pkgname=qcom-chicdk-kodiak
pkgver=1.0.12
pkgrel=1
pkgdesc="Qualcomm CHI-CDK camera prebuilt for Kodiak (QCM6490)"
arch=('aarch64')
url="https://softwarecenter.qualcomm.com"
license=('LicenseRef-Qualcomm-Proprietary')
depends=('qcom-camx-kodiak' 'qcom-adreno-opencl-bin' 'ocl-icd')
options=('!strip')

_datestamp=260224.1

source=("https://qartifactory-edge.qualcomm.com/artifactory/qsc_releases/software/chip/component/camx.qclinux.0.0/${_datestamp}/prebuilt_yocto/chicdk-kodiak_${pkgver}_armv8-2a.tar.gz")
sha256sums=('56c96dc899c9c71a66025b5ffa055c99eca5e77619ea21d3349e1f257c76e510')

package() {
  cd "$srcdir"

  # Binary
  install -Dm755 usr/bin/camx/kodiak/nativehaltest \
    "$pkgdir/usr/bin/camx/kodiak/nativehaltest"

  # Libraries under usr/lib/camx/kodiak/ (includes camera/, camera/components/, hw/)
  install -dm755 "$pkgdir/usr/lib/camx/kodiak/camera/components"
  install -dm755 "$pkgdir/usr/lib/camx/kodiak/hw"
  cp -a usr/lib/camx/kodiak/* "$pkgdir/usr/lib/camx/kodiak/"

  # License
  install -Dm644 __LIC__/Qualcomm-Technologies-Inc.-Proprietary \
    "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
