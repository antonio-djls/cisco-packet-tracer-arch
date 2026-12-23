## Instalação do Cisco Packet Tracer no Arch Linux e Omarchy

O `PKGBUILD` extrai o AppImage do instalador oficial do Ubuntu e gera um pacote para Arch Linux x86-64. O instalador e os arquivos da Cisco ficam no seu computador.

1. Instale o `base-devel`, se necessário.

   ```bash
   sudo pacman -S --needed base-devel
   ```

2. Baixe o `CiscoPacketTracer_901_Ubuntu_64bit.deb` pela [Cisco Networking Academy](https://www.netacad.com/) e coloque o arquivo na mesma pasta do `PKGBUILD`.
3. Nessa pasta, gere e instale o pacote.

   ```bash
   makepkg -s
   sudo pacman -U ./cisco-packet-tracer-9.0.1-1-x86_64.pkg.tar.zst
   ```

Abra **Cisco Packet Tracer** pelo menu ou rode `packettracer` no terminal e entre com sua conta Cisco.
