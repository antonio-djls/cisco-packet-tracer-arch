# Cisco Packet Tracer para Arch Linux e Omarchy

Este repositório contém um `PKGBUILD` que transforma o instalador oficial do Cisco Packet Tracer 9.0.1 para Ubuntu em um pacote Arch Linux x86-64. O instalador contém um AppImage; o processo extrai seu conteúdo e cria um pacote com atalho no menu, comando `packettracer` e tipos de arquivo. O aplicativo extraído não precisa de FUSE.

O software da Cisco é proprietário e não está incluído neste repositório. Obtenha o instalador pela [Cisco Networking Academy](https://www.netacad.com/) e consulte os termos da Cisco incluídos nele. Este projeto não é afiliado à Cisco.

## Como o pacote é montado

O `PKGBUILD` define o pacote `cisco-packet-tracer` para Arch Linux x86-64. Ao executar `makepkg -s`, o `makepkg` resolve as dependências declaradas e confere o SHA-256 do instalador local antes de montar o pacote.

1. A função `package()` usa o `bsdtar` para ler o arquivo `data.tar.xz` dentro do instalador `.deb` e extrair seu conteúdo no diretório de trabalho do `makepkg`.
2. A função executa `packettracer.AppImage --appimage-extract` para extrair o conteúdo do AppImage em `squashfs-root`.
3. O executável e as bibliotecas extraídos entram no pacote sob `/opt/cisco-packet-tracer`. A função também inclui o script em `/usr/bin/packettracer`, o atalho em `/usr/share/applications`, o ícone, as definições de tipos de arquivo da Cisco e a licença que acompanha o aplicativo.
4. O `makepkg` gera um arquivo `.pkg.tar.zst`, que o `pacman` usa para instalar e registrar os arquivos no sistema.

## O que o script `packettracer` faz

O script roda quando você chama `packettracer` no terminal ou abre o aplicativo pelo atalho. Define `PT9HOME` como `/opt/cisco-packet-tracer` e coloca os diretórios de bibliotecas do pacote no início de `LD_LIBRARY_PATH`, preservando os caminhos já definidos no ambiente. Configura `QT_QUICK_BACKEND=auto` e muda para o diretório do executável da Cisco.

Por fim, usa `exec` para substituir o processo do script pelo executável `PacketTracer`, repassando todos os argumentos. Por exemplo, `packettracer "minha rede.pkt"` passa o caminho do arquivo como um único argumento, mesmo com espaços no nome. O atalho usa o mesmo script para encaminhar arquivos abertos pelo ambiente gráfico.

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
