## Install Cisco Packet Tracer on Arch Linux and Omarchy

The `PKGBUILD` extracts the AppImage from the official Ubuntu installer and builds an Arch Linux package for x86-64. The installer and extracted Cisco files stay on your computer.

1. Install `base-devel` if needed.

   ```bash
   sudo pacman -S --needed base-devel
   ```

2. Download `CiscoPacketTracer_901_Ubuntu_64bit.deb` from [Cisco Networking Academy](https://www.netacad.com/) and place it in the same directory as the `PKGBUILD`.
3. Build and install the package from that directory.

   ```bash
   makepkg -s
   sudo pacman -U ./cisco-packet-tracer-9.0.1-1-x86_64.pkg.tar.zst
   ```

Open **Cisco Packet Tracer** from the application menu or run `packettracer` in a terminal, then sign in with your Cisco account.
