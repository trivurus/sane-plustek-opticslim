# Maintainer: trivurus <trivurus@users.noreply.github.com>
# License: Personal and Non-Commercial Binary License Agreement

pkgname=sane-plustek-opticslim-bin
pkgver=1.6.0
pkgrel=1
pkgdesc="SANE backend, CLI/GUI scanner configurator, PDF generator, and button daemon for Plustek OpticSlim 1180 / 1680 / 2680 (GL126, x86_64)"
arch=('x86_64')
url="https://github.com/trivurus/sane-plustek-opticslim"
license=('LicenseRef-Personal-NonCommercial')
depends=('libusb' 'sane')
optdepends=('gtk3: graphical scanner & front-panel button settings (gl126_tool --config-gui)'
            'libnotify: desktop toast notifications for front-panel buttons'
            'tesseract: searchable PDF text recognition for the OCR button'
            'ocrmypdf: PDF/A searchable OCR optimization for the OCR button')
provides=('sane-plustek-opticslim' 'sane-plustek-gl126')
conflicts=('sane-plustek-opticslim' 'sane-plustek-gl126' 'sane-plustek-gl126-bin')
replaces=('sane-plustek-gl126-bin')
options=('!strip' '!debug')
install=sane-plustek-opticslim.install
backup=('etc/sane.d/gl126.conf'
        'etc/sane.d/gl126/buttons.conf')
source_x86_64=("https://github.com/trivurus/sane-plustek-opticslim/releases/download/v${pkgver}/plustek-opticslim-${pkgver}-linux-x86_64.tar.gz")
sha256sums_x86_64=('a49289bc7137552b16b3e1b228342bf7b17171cb248a08f80976d9aa10102fd1')

package() {
    local _srcroot="$srcdir/plustek-opticslim-${pkgver}-linux-x86_64"
    [[ -d "$_srcroot" ]] || _srcroot="$startdir"

    install -Dm755 "$_srcroot/bin/x86_64/gl126_tool" "$pkgdir/usr/bin/gl126_tool"
    install -Dm755 "$_srcroot/bin/x86_64/libsane-gl126.so.1.0.63" "$pkgdir/usr/lib/sane/libsane-gl126.so.1.0.63"
    ln -sf libsane-gl126.so.1.0.63 "$pkgdir/usr/lib/sane/libsane-gl126.so.1"
    ln -sf libsane-gl126.so.1 "$pkgdir/usr/lib/sane/libsane-gl126.so"
    install -Dm644 "$_srcroot/configs/gl126.conf" "$pkgdir/etc/sane.d/gl126.conf"
    install -dm755 "$pkgdir/etc/sane.d/gl126"
    install -Dm644 "$_srcroot/configs/buttons.conf" "$pkgdir/etc/sane.d/gl126/buttons.conf"
    install -dm755 "$pkgdir/etc/sane.d/dll.d"
    printf "gl126\n" > "$pkgdir/etc/sane.d/dll.d/gl126"
    install -Dm644 "$_srcroot/configs/66-plustek-gl126.rules" "$pkgdir/usr/lib/udev/rules.d/66-plustek-gl126.rules"
    install -Dm644 "$_srcroot/configs/gl126-buttons.service" "$pkgdir/usr/lib/systemd/user/gl126-buttons.service"
    install -dm755 "$pkgdir/usr/lib/systemd/user/default.target.wants"
    ln -sf ../gl126-buttons.service "$pkgdir/usr/lib/systemd/user/default.target.wants/gl126-buttons.service"
    install -Dm644 "$_srcroot/configs/plustek-gl126-settings.desktop" "$pkgdir/usr/share/applications/plustek-gl126-settings.desktop"
    install -Dm644 "$_srcroot/LICENSE" "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}