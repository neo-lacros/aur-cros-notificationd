# Maintainer: Shadichy <shadichy@blisslabs.org>

pkgname=cros-notificationd
pkgver=0.0.1.r16178
pkgrel=1
pkgdesc='ChromiumOS notification daemon for Linux guest environments'
arch=('x86_64')
url='https://chromium.googlesource.com/chromiumos/platform2/+/HEAD/vm_tools/notificationd'
license=('BSD-3-Clause')
depends=('dbus' 'cros-libbrillo' 'cros-libchrome' 'wayland')
makedepends=('cros-common-mk' 'cros-system-api' 'gn' 'ninja' 'clang' 'lld' 'llvm' 'compiler-rt' 'git' 'pkgconf' 'wayland-protocols' 'python')
source=(
  'git+https://chromium.googlesource.com/chromiumos/platform2.git#branch=main'
  'cros-notificationd.service'
  'org.freedesktop.Notifications.service'
  'LICENSE'
  '0001-guest-build-minimal.patch'
  '0002-notificationd-add-all-group.patch'
  '0003-wayland-protocol-public-deps.patch'
)
sha256sums=('SKIP'
            '4814c2a224dbd8c625d7987cad7a69ebeae5ac59ec8107f9dba0a96109153964'
            '23af5359e700f359fc08b6e7fcaea3c66c8203406f0d21a176bac68fb834f99b'
            'd20e000b94db73939f262badd4994a6451c7f61ddd192e13c90f48399af2c9c6'
            'a8db5cf0d75f7c55febb7099e2dd12c36425fb219f7bfdf4f5db831afbf03789'
            '957d92f9902fdae9ac17f91d510124efb036c368f39b43aa2d57b8c3c9918bb2'
            '02d73cb2357d0e1ca8ceedd0f23e88c2e6edd666c2c04b540012fd94fe2e7080')

_src_root() {
  local local_src="${CROS_LOCAL_SRC:-}"
  if [[ -n "${local_src}" && -d "${local_src}/tree/src/platform2" ]]; then
    printf '%s\n' "${local_src}/tree/src/platform2"
  elif [[ -n "${local_src}" && -d "${local_src}/src/platform2" ]]; then
    printf '%s\n' "${local_src}/src/platform2"
  elif [[ -n "${local_src}" && -d "${local_src}/platform2" ]]; then
    printf '%s\n' "${local_src}/platform2"
  else
    printf '%s\n' "${srcdir}/platform2"
  fi
}

prepare() {
  local src_dir
  src_dir="$(_src_root)"

  rm -rf "${srcdir}/work"
  mkdir -p "${srcdir}/work/vm_tools"
  tar -C "${src_dir}" \
    --exclude='./.git' \
    -cf - \
    vm_tools/notificationd \
    vm_tools/sommelier \
    vm_tools/guest \
    vm_tools/syslog | tar -C "${srcdir}/work" -xf -

  patch -d "${srcdir}/work" -Np1 -i "${srcdir}/0001-guest-build-minimal.patch"
  patch -d "${srcdir}/work" -Np1 -i "${srcdir}/0002-notificationd-add-all-group.patch"
  patch -d "${srcdir}/work" -Np1 -i "${srcdir}/0003-wayland-protocol-public-deps.patch"

  # Provide virtwl UAPI header expected by notificationd on ChromeOS.
  install -Dm644 \
    "${srcdir}/work/vm_tools/sommelier/virtualization/linux-headers/virtwl.h" \
    "${srcdir}/work/linux/virtwl.h"
}

build() {
  export CC=clang
  export CXX=clang++
  export AR=llvm-ar
  export NM=llvm-nm

  rm -rf "${srcdir}/out"
  platform2-arch-build \
    --pkg vm_tools/notificationd \
    --src "${srcdir}/work/vm_tools/notificationd" \
    --out "${srcdir}/out" \
    --extra-subdir vm_tools/sommelier="${srcdir}/work/vm_tools/sommelier" \
    --extra-subdir vm_tools/guest="${srcdir}/work/vm_tools/guest" \
    --extra-subdir vm_tools/syslog="${srcdir}/work/vm_tools/syslog" \
    --extra-subdir linux="${srcdir}/work/linux" \
    --action deviterate
}

package() {
  platform2-arch-build \
    --pkg vm_tools/notificationd \
    --src "${srcdir}/work/vm_tools/notificationd" \
    --out "${srcdir}/out" \
    --extra-subdir vm_tools/sommelier="${srcdir}/work/vm_tools/sommelier" \
    --extra-subdir vm_tools/guest="${srcdir}/work/vm_tools/guest" \
    --extra-subdir vm_tools/syslog="${srcdir}/work/vm_tools/syslog" \
    --extra-subdir linux="${srcdir}/work/linux" \
    --action install | cros-install-to-pkgdir --pkgdir "${pkgdir}" --usr-merge

  install -Dm755 "${srcdir}/out/out/Default/notificationd" \
    "${pkgdir}/usr/bin/notificationd"
  install -Dm644 "${srcdir}/cros-notificationd.service" \
    "${pkgdir}/usr/lib/systemd/user/cros-notificationd.service"
  install -Dm644 "${srcdir}/org.freedesktop.Notifications.service" \
    "${pkgdir}/usr/share/dbus-1/services/org.freedesktop.Notifications.service"
  install -Dm644 "${srcdir}/LICENSE" \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
