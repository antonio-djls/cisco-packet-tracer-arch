# Cisco Packet Tracer para Arch Linux e Omarchy

Este repositório contém um `PKGBUILD` que transforma o instalador oficial do Cisco Packet Tracer 9.0.1 para Ubuntu em um pacote Arch Linux x86-64. O instalador contém um AppImage; o processo extrai seu conteúdo e cria um pacote com atalho no menu, comando `packettracer` e tipos de arquivo. O aplicativo extraído não precisa de FUSE.

O software da Cisco é proprietário e não está incluído neste repositório. Obtenha o instalador pela [Cisco Networking Academy](https://www.netacad.com/) e consulte os termos da Cisco incluídos nele. Este projeto não é afiliado à Cisco.

## Gerar o pacote

1. Instale as ferramentas de compilação do Arch, incluindo `base-devel`.
2. Baixe o arquivo oficial `CiscoPacketTracer_901_Ubuntu_64bit.deb` e coloque-o nesta pasta. O arquivo usado neste projeto tem SHA-256 `3683dd87e779885372ae9a35c1a6e594d12f493e649e7c697408729c1459479b`; o `makepkg` verifica esse valor. Versões ou arquivos diferentes exigem revisão do PKGBUILD e do checksum.
3. Execute como usuário comum, dentro desta pasta:

   ```bash
   makepkg -s
   ```

4. Instale o pacote gerado:

   ```bash
   sudo pacman -U ./cisco-packet-tracer-9.0.1-1-x86_64.pkg.tar.zst
   ```

Abra **Cisco Packet Tracer** no menu ou execute `packettracer`. Para remover o pacote, use `sudo pacman -R cisco-packet-tracer`.

## Se o login abrir no navegador errado

Em uma instalação Omarchy, a autenticação funcionou copiando o endereço completo da página de login aberta no Chromium para uma nova aba no Brave, mantendo o Packet Tracer aberto. Gere um endereço novo em cada tentativa e conclua o login no Brave. Se a janela modal de login atrapalhar a troca de janelas, mova-a temporariamente para outro workspace. Não compartilhe nem armazene o endereço pessoal de autenticação, senhas ou códigos.

## Conteúdo

- `PKGBUILD`: extrai o instalador da Cisco e monta o pacote Arch.
- `packettracer`: inicia o programa com as bibliotecas fornecidas pela Cisco.
- `cisco-packet-tracer.desktop`: adiciona o aplicativo ao menu.
