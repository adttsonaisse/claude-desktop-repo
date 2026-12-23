# Maintainer: adttsonaisse <adttsonaisse@users.noreply.github.com>
pkgname=claude-desktop
pkgver=19.56994.1
pkgrel=1
pkgdesc='Official Claude AI desktop app from Anthropic — Chat, Cowork, and Claude Code'
arch=('x86_64')
url='https://claude.com/download'
license=('LicenseRef-Proprietary')
depends=(
  'alsa-lib'
  'at-spi2-core'
  'bubblewrap'
  'cairo'
  'dbus'
  'expat'
  'gcc-libs'
  'glib2'
  'glibc'
  'gtk3'
  'hicolor-icon-theme'
  'libcap-ng'
  'libcups'
  'libdrm'
  'libnotify'
  'libpipewire'
  'libseccomp'
  'libsecret'
  'libx11'
  'libxcb'
  'libxcomposite'
  'libxdamage'
  'libxext'
  'libxfixes'
  'libxkbcommon'
  'libxrandr'
  'libxtst'
  'mesa'
  'nspr'
  'nss'
  'pango'
  'socat'
  'systemd-libs'
  'util-linux-libs'
  'virtiofsd'
  'xdg-desktop-portal'
  'xdg-utils'
  'qemu-system-x86'
  'edk2-ovmf'
)
optdepends=(
  'gnome-keyring: credential storage via Secret Service (GNOME)'
  'kwallet: credential storage (KDE Plasma)'
  'libayatana-appindicator: system tray icon'
  'openssh: system SSH client for remote sessions'
  'xdg-desktop-portal-gtk: portal backend for GTK desktops'
  'xdg-desktop-portal-kde: portal backend for KDE Plasma'
)
conflicts=('claude' 'claude-desktop-bin')
options=('!strip' '!debug')
noextract=("claude-desktop_${pkgver}_amd64.deb")
source=(
  "claude-desktop_${pkgver}_amd64.deb::https://downloads.claude.ai/claude-desktop/apt/stable/pool/main/c/claude-desktop/claude-desktop_19.56994.1_amd64.deb"
  'claude-desktop.sh'
)
sha256sums=(
  '6e21df9869669ed53585bf2c6d16e8b8d8f07a5eb26d259f2bd3b2490fe887b0'
  '2b50c019e70b263750255c446bab8db6ab1e50c7396d37ef6547cf118131da65'
)

package() {
  bsdtar -xOf "${srcdir}/claude-desktop_${pkgver}_amd64.deb" 'data.tar.*' | bsdtar -xpf - -C "${pkgdir}"
  rm -rf "${pkgdir}/etc/apt" "${pkgdir}/etc/cron.daily" "${pkgdir}/usr/share/lintian"

  rm -f "${pkgdir}/usr/bin/claude-desktop"
  install -Dm755 "${srcdir}/claude-desktop.sh" "${pkgdir}/usr/bin/claude-desktop"

  chmod 4755 "${pkgdir}/usr/lib/claude-desktop/chrome-sandbox" 2>/dev/null || true

  # Cowork compatibility shims
  ln -sfn ../lib/virtiofsd "${pkgdir}/usr/bin/virtiofsd"
  install -d "${pkgdir}/usr/share/edk2"
  ln -sfn x64/OVMF_CODE.4m.fd "${pkgdir}/usr/share/edk2/OVMF_CODE_4M.fd"
  ln -sfn x64/OVMF_VARS.4m.fd "${pkgdir}/usr/share/edk2/OVMF_VARS_4M.fd"

  if [[ -f "${pkgdir}/usr/share/doc/claude-desktop/copyright" ]]; then
    install -Dm644 "${pkgdir}/usr/share/doc/claude-desktop/copyright" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
  fi
}
