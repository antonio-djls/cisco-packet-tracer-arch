pkgname=cisco-packet-tracer
pkgver=9.0.1
pkgrel=1
pkgdesc='Cisco Packet Tracer network simulation software'
arch=('x86_64')
url='https://www.netacad.com/courses/packet-tracer'
license=('custom')
depends=('alsa-lib' 'bash' 'gcc-libs' 'glibc' 'libx11' 'libxcb' 'libxkbcommon-x11' 'nss' 'xdg-utils')
options=('!strip' '!debug')
source=('CiscoPacketTracer_901_Ubuntu_64bit.deb' 'packettracer' 'cisco-packet-tracer.desktop')
sha256sums=('3683dd87e779885372ae9a35c1a6e594d12f493e649e7c697408729c1459479b' 'SKIP' 'SKIP')
noextract=('CiscoPacketTracer_901_Ubuntu_64bit.deb')

package() {
  cd "$srcdir"
  bsdtar -xOf CiscoPacketTracer_901_Ubuntu_64bit.deb data.tar.xz | bsdtar --no-same-owner -xf -
  ./opt/pt/packettracer.AppImage --appimage-extract > /dev/null
  install -d "$pkgdir/opt/cisco-packet-tracer" "$pkgdir/usr/share/mime/packages"
  cp -a --no-preserve=ownership squashfs-root/opt squashfs-root/usr/lib "$pkgdir/opt/cisco-packet-tracer/"
  install -Dm755 "$srcdir/packettracer" "$pkgdir/usr/bin/packettracer"
  install -Dm644 "$srcdir/cisco-packet-tracer.desktop" "$pkgdir/usr/share/applications/cisco-packet-tracer.desktop"
  install -Dm644 squashfs-root/app.png "$pkgdir/usr/share/icons/hicolor/48x48/apps/cisco-packet-tracer.png"
  install -Dm644 squashfs-root/license.txt "$pkgdir/usr/share/licenses/$pkgname/license.txt"
  install -m644 squashfs-root/usr/share/mime/packages/cisco-*.xml "$pkgdir/usr/share/mime/packages/"
}
