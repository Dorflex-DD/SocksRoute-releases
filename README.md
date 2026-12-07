<p align="center">
  <img src="telas/3-visuais/01-hero-moderno-escuro.png" alt="SocksRoute — Visual Moderno Escuro" width="100%">
</p>

<h1 align="center">SocksRoute</h1>

<p align="center">
  <a href="https://github.com/Dorflex-DD/SocksRoute-releases/releases/latest"><img src="https://img.shields.io/badge/vers%C3%A3o-v2.0.9-0B5CAD" alt="Versão v2.0.9"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011%20(x64)-0078D4" alt="Windows 10 e 11 x64">
  <img src="https://img.shields.io/badge/WinUI%203-.NET%2011%20Native%20AOT-512BD4" alt="WinUI 3 Native AOT">
  <img src="https://img.shields.io/badge/Motor-Rust%20Nativo-B7410E" alt="Motor em Rust">
  <img src="https://img.shields.io/badge/Visuais-Moderno%20%7C%20W7%20Normal%20%7C%20Cl%C3%A1ssico-2EA44F" alt="3 Visuais Integrados">
  <img src="https://img.shields.io/badge/Atualiza%C3%A7%C3%A3o-ECDSA%20P--256-F28C28" alt="Assinatura ECDSA P-256">
</p>

<p align="center">
  <b>Roteamento inteligente de tráfego por programa, domínio ou rede no Windows (SOCKS5, SSH e HTTP) com motor nativo de alta performance e 3 visuais integrados.</b><br>
  <sub><i>Smart Windows per-app, per-domain and per-subnet traffic router (SOCKS5, SSH and HTTP) with native high-performance engine and 3 integrated themes.</i></sub>
</p>

<p align="center">
  <a href="https://github.com/Dorflex-DD/SocksRoute-releases/releases/latest"><b>⬇️ Baixar versão / Download</b></a> ·
  <a href="#os-3-visuais-integrados-na-mesma-versão">3 Visuais</a> ·
  <a href="#principais-funcionalidades">Funcionalidades</a> ·
  <a href="#galeria-de-telas">Galeria</a> ·
  <a href="#instalação-requisitos-e-segurança">Instalação</a> ·
  <a href="#english">English</a>
</p>

> ⚠️ **Aviso:** aos finais de semana (sábado e domingo) o acesso público aos canais de atualização pode ficar fechado. / *Public access may be restricted on weekends.*

---

## Novidades da versão 2.0.9

- Os comandos da bandeja respondem em sequência, inclusive depois de trocar a saída. Sair encerra a janela e seu processo.
- Backup e Dados permite escolher os cadastros, exportar com senha, conferir o que será importado e desfazer a importação. A mesclagem preserva os cadastros que já existem.
- Em Windows e Bandeja, a cópia portátil volta a oferecer as ações de instalar, iniciar, atualizar e remover o serviço.
- Cancelar nas configurações desfaz a mudança de início com o Windows. A planilha de conexões preserva as colunas e os campos que contêm aspas ou quebras de linha.

## Os 3 Visuais Integrados na Mesma Versão

Um **único executável portátil** trazendo os **3 visuais oficiais integrados**, com troca imediata e sem reiniciar em **Configurações → Aparência**:

<table>
  <tr>
    <td width="50%" align="center">
      <img src="telas/3-visuais/01-hero-moderno-escuro.png" alt="SocksRoute Moderno Escuro" width="100%"><br>
      <b>Moderno (Fluent 2 / Carbon Pro — Escuro)</b><br>
      <sub>Mica/Acrylic GPU · Paleta Azul Ardósia · Paleta de comandos <code>Ctrl+K</code></sub>
    </td>
    <td width="50%" align="center">
      <img src="telas/3-visuais/02-moderno-claro.png" alt="SocksRoute Moderno Claro" width="100%"><br>
      <b>Moderno (Fluent 2 / Carbon Pro — Claro)</b><br>
      <sub>Alto contraste · Ícones vetoriais · Listas virtualizadas fluidas</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="telas/3-visuais/03-w7-normal.png" alt="SocksRoute Windows 7 Normal" width="100%"><br>
      <b>Windows 7 Normal (Basic Oficial)</b><br>
      <sub>Moldura azul-clara opaca fiel · Grupos clássicos · Botões 50/51%</sub>
    </td>
    <td width="50%" align="center">
      <img src="telas/3-visuais/04-w7-classico.png" alt="SocksRoute Windows 7 Clássico" width="100%"><br>
      <b>Windows 7 Clássico</b><br>
      <sub>Relevo 3D tradicional · Barra azul-marinho · Zero bordas arredondadas</sub>
    </td>
  </tr>
</table>

---

## Principais Funcionalidades

| Recurso / Feature | O que oferece / What it provides |
|---|---|
| **Regras por domínio, IP e rede** | Defina exatamente quais domínios (*.empresa.local), IPs e sub-redes saem por cada servidor; o restante segue direto pela rede padrão.<br><sub>*Route specific domains, IPs and CIDR subnets through chosen servers while keeping normal traffic direct.*</sub> |
| **Roteamento por programa (.exe)** | Associe um servidor ou regra exclusivamente aos aplicativos selecionados, sem configurar proxy manualmente dentro deles.<br><sub>*Bind routing rules to specific executables without per-app proxy configuration.*</sub> |
| **TCP, UDP e controle de QUIC** | Suporte a TCP e UDP sobre SOCKS5/SSH/HTTP com opção de bloqueio de QUIC para garantir roteamento fiel nos navegadores.<br><sub>*TCP and UDP forwarding with optional QUIC blocking for reliable browser routing.*</sub> |
| **DNS inteligente e Hosts locais** | Resolução via servidor remoto, DNS local ou entradas fixas integradas, além de ferramenta *Testar destino* em um clique.<br><sub>*Remote/local DNS resolution, custom hosts entries and instant route testing.*</sub> |
| **Conexões ao vivo & Ícone do relógio** | Acompanhe em tempo real cada conexão ativa, troque o perfil pelo ícone da bandeja e pause/ative tudo sem fechar janelas.<br><sub>*Live connection inspector and quick tray menu controls.*</sub> |
| **3 visuais na mesma versão** | Alterne ao vivo entre **Moderno (Fluent 2 Escuro/Claro)**, **Windows 7 Normal (Basic)** e **Windows 7 Clássico**, sem instalar nada extra.<br><sub>*Instant switching between **Modern Fluent 2 (Dark/Light)**, **Windows 7 Basic** and **Windows 7 Classic**.*</sub> |
| **Ícone ao lado do relógio & Segurança** | Preferência sincronizada entre bandeja e *Configurações → Windows*, além de ação **Voltar à versão anterior** preservando seus dados e configurações.<br><sub>*System tray toggle, instant rollback preserving user data, and verified ECDSA P-256 updates.*</sub> |

---

## Galeria de Telas

<table>
  <tr>
    <td width="50%" align="center">
      <img src="telas/3-visuais/05-funcionalidade-1.png" alt="Cadastro e prioridade de servidores (SOCKS5, SSH e HTTP) / Servers management" width="100%"><br>
      <sub><b>Cadastro e prioridade de servidores (SOCKS5, SSH e HTTP) / Servers management</b></sub>
    </td>
    <td width="50%" align="center">
      <img src="telas/3-visuais/06-funcionalidade-2.png" alt="Regras por domínio, wildcard, IP/CIDR e executável / Domain, IP & app rules" width="100%"><br>
      <sub><b>Regras por domínio, wildcard, IP/CIDR e executável / Domain, IP & app rules</b></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="telas/3-visuais/07-funcionalidade-3.png" alt="Monitor de conexões ao vivo e diagnóstico de rota / Live connections monitor" width="100%"><br>
      <sub><b>Monitor de conexões ao vivo e diagnóstico de rota / Live connections monitor</b></sub>
    </td>
    <td width="50%" align="center">
      <img src="telas/3-visuais/08-funcionalidade-4.png" alt="Paleta de comandos (Ctrl+K) e atalhos operacionais / Command Palette (Ctrl+K)" width="100%"><br>
      <sub><b>Paleta de comandos (Ctrl+K) e atalhos operacionais / Command Palette (Ctrl+K)</b></sub>
    </td>
  </tr>
</table>

---

## Instalação, Requisitos e Segurança

Para atualizar, abra **Configurações → Atualizações**. Na v2.0.1, **Abrir página de lançamentos** leva aos downloads. Se usa a portátil, saia do aplicativo, guarde uma cópia da pasta atual e extraia o conteúdo da pasta `SocksRoute` do ZIP onde já está o `SocksRoute.exe`, preservando a pasta `Dados`. Se usa a instalação MSI, execute o instalador do idioma desejado sobre a instalação existente. Se a v2.0.6 instalada informar que o serviço está sem dono e bloquear a atualização, feche o SocksRoute e execute o instalador MSI v2.0.9 sobre a instalação existente. Mantenha a pasta `Dados` no lugar.

- **Sistema:** Windows 10 ou Windows 11 (64 bits, x64).
- **Portátil autossuficiente (.NET 11 Native AOT + Windows App SDK):** não exige instalar runtime .NET separado no computador. Basta extrair o pacote portátil .zip (ou instalar o .msi quando disponível) e executar.
- **Atualizações verificadas criptograficamente:** cada lançamento publicado acompanha lista SHA256.txt assinada por **ECDSA P-256** (SHA256.txt.sig) — o aplicativo valida a assinatura antes de aplicar qualquer atualização ou voltar à versão anterior.
- **Canais oficiais:** Canal principal no GitLab: [**fabioffg/SocksRoute**](https://gitlab.com/fabioffg/SocksRoute) · [Visão geral da suíte](https://github.com/Dorflex-DD) · [Perfil no GitLab](https://gitlab.com/fabioffg)

---

## English

**SocksRoute (v2.0.9)** runs on **Windows 10 / 11 (x64)** using **WinUI 3 + .NET 11 Native AOT + a native Rust engine**, shipping all **three official themes in the same portable executable** (**Modern Fluent 2 Dark/Light**, **Windows 7 Basic**, and **Windows 7 Classic**). No separate .NET runtime installation is required, and updates + rollback are verified via **ECDSA P-256** (SHA256.txt.sig).

---

### Uso e Licença / License & Access

Aplicativo proprietário. Uso permitido somente mediante autorização por escrito do autor.
Para solicitar acesso ou autorização, envie um e-mail para **fabio.s91@icloud.com** informando **$title** no assunto.

© 2024-2026 Fabio Fernando Giacomelli. Todos os direitos reservados.