<p align="center">
  <img src="docs/imagens/03-windows7-basic.png" alt="SocksRoute — Windows 7 Basic" width="100%">
</p>

<h1 align="center">SocksRoute</h1>

<p align="center">
  <a href="https://github.com/Dorflex-DD/SocksRoute-releases/releases/download/v3.1.23/SocksRoute_v3.1.23_executavel_sem-runtime.zip"><img src="https://img.shields.io/badge/vers%C3%A3o-v3.1.23-0B5CAD" alt="Versão 3.1.23"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011%20(x64)-0078D4" alt="Windows 10 e 11 x64">
  <img src="https://img.shields.io/badge/Visuais-Windows%2011%20%7C%20Windows%207%20%7C%20Cl%C3%A1ssico-2EA44F" alt="3 visuais">
  <img src="https://img.shields.io/badge/Idiomas-Portugu%C3%AAs%20%7C%20English-6E40C9" alt="Português e English">
</p>

<p align="center">
  <b>Cada programa, domínio ou rede sai pelo servidor que você escolher — sem configurar nada no programa.</b><br>
  <sub><i>Each program, domain or network goes out through the server you choose — with nothing to configure in the program.</i></sub>
</p>

<p align="center">
  <a href="https://github.com/Dorflex-DD/SocksRoute-releases/releases/download/v3.1.23/SocksRoute_v3.1.23_executavel_sem-runtime.zip"><b>⬇️ Baixar a v3.1.23 / Download</b></a> ·
  <a href="#novidades-da-v3123">Novidades</a> ·
  <a href="#três-visuais-no-mesmo-app">3 visuais</a> ·
  <a href="#o-que-ele-faz">Funcionalidades</a> ·
  <a href="#telas">Telas</a> ·
  <a href="#baixar-e-instalar">Baixar</a> ·
  <a href="#english">English</a>
</p>

> ⚠️ **Aviso:** aos finais de semana (sábado e domingo) o acesso aos canais de atualização pode ficar fechado. / *Update channels may be closed on weekends.*

SocksRoute é um cliente de roteamento para Windows: você cadastra seus servidores (Socks5, SSH ou HTTP), diz quais destinos saem por cada um e liga. O resto continua saindo pela rede normal.

---

## Novidades da v3.1.23

- A busca por novas versões roda em segundo plano. Para atualizar, abra **Configurações → Atualizações** e clique uma vez em **Baixar e instalar**.
- O SocksRoute reinicia e confere a versão do serviço desta instalação. Se o serviço ainda estiver na versão antiga, o app solicita o reinício dele.
- Quem está na v3.1.22 ou em uma versão anterior ainda pode ver a confirmação antiga ao instalar esta versão.

<details>
<summary><b>Versões 3.1.0 e 3.1.1</b></summary>

- **3.1.1** — Configurações abre menor, do tamanho do conteúdo; em Backup, os botões não passam mais da borda em 125% e 150%; "Procurar nas configurações" não fica cortado.
- **3.1.0** — Três visuais (Windows 11, Windows 7 Basic e Windows Clássico); um só "Tamanho da interface" (80% a 150%); "Desligar o roteamento" no menu do relógio desliga sempre.
</details>

---

## Três visuais no mesmo app

Troque na hora em **Configurações → Aparência**, sem reiniciar. Quem atualiza continua com o visual que tinha.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/imagens/01-windows11-escuro.png" alt="Windows 11 escuro" width="100%"><br>
      <b>Windows 11 — escuro</b><br>
      <sub>Claro, escuro ou igual ao Windows · 8 cores de destaque</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/imagens/02-windows11-claro.png" alt="Windows 11 claro" width="100%"><br>
      <b>Windows 11 — claro</b><br>
      <sub>Ícones de linha fina · listas leves</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/imagens/03-windows7-basic.png" alt="Windows 7 Basic" width="100%"><br>
      <b>Windows 7 Basic</b><br>
      <sub>Moldura opaca com 10 cores de janela · barra de menus</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/imagens/04-windows-classico.png" alt="Windows Clássico" width="100%"><br>
      <b>Windows Clássico</b><br>
      <sub>Cinza com relevo 3D · barra azul-marinho · cantos retos</sub>
    </td>
  </tr>
</table>

---

## O que ele faz

| | |
|---|---|
| **Regras por destino** | Domínios, `*.domínios`, IPs e redes inteiras, cada um pela saída escolhida. Vale a primeira regra que combina. |
| **Vários servidores** | Socks5, SSH e HTTP, mais as saídas locais da máquina. Modo Automático (pelas regras) ou um servidor só. |
| **Por programa** | Um servidor pode valer só para os programas que você indicar. |
| **TCP e UDP** | Com opção de bloquear QUIC para o navegador usar o caminho certo. |
| **DNS** | Resolvido pelo servidor, pelo computador ou com nomes fixos, como no arquivo hosts. |
| **Seu tráfego ao vivo** | O desenho da tela principal mostra por onde cada coisa sai agora; as conexões e o registro mostram o que passou e o que falhou. |
| **Testar destino** | Digite um domínio ou IP e veja por onde ele sairia com as regras de agora. |
| **Menu ao lado do relógio** | Liga, desliga e troca a saída sem abrir a janela; a cor na frente do servidor mostra o estado. |
| **Credenciais protegidas** | Usuário e senha guardados uma vez, protegidos, e escolhidos nos servidores. |
| **Backup** | Escolha o que exportar (com ou sem senhas), confira antes de importar e desfaça a importação se precisar. |
| **Atualização verificada** | O app mostra novas versões em Configurações, confere a assinatura digital do pacote antes de instalar e permite voltar à versão anterior. |

---

## Telas

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/imagens/05-regras.png" alt="Regras" width="100%"><br>
      <sub><b>Regras</b> — cada destino com a sua saída</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/imagens/06-editar-servidor.png" alt="Editar servidor" width="80%"><br>
      <sub><b>Servidor</b> — Socks5, SSH ou HTTP, destinos e programas</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/imagens/09-menu-saida.png" alt="Menu Saída" width="100%"><br>
      <sub><b>Saída</b> — Automático, saídas locais ou um servidor</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/imagens/07-testar-destino.png" alt="Testar destino" width="80%"><br>
      <img src="docs/imagens/08-credenciais.png" alt="Credenciais" width="100%"><br>
      <sub><b>Testar destino</b> e <b>Credenciais</b></sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img src="docs/imagens/10-configuracoes-aparencia.png" alt="Configurações - Aparência" width="80%"><br>
      <sub><b>Configurações → Aparência</b> — estilo, cor da janela, tamanho da interface e idioma</sub>
    </td>
  </tr>
</table>

*As telas usam dados fictícios.*

---

## Baixar e instalar

- **[SocksRoute v3.1.23 — portátil (.zip)](https://github.com/Dorflex-DD/SocksRoute-releases/releases/download/v3.1.23/SocksRoute_v3.1.23_executavel_sem-runtime.zip)**
- **Precisa estar instalado:** [.NET 11 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/11.0) · Windows 10 ou 11, 64 bits.
- **Portátil:** extraia o zip e abra o `socksroute.exe`. Seus dados ficam na pasta `dados`, ao lado do programa.
- **Já usa o SocksRoute?** Use a atualização pelo próprio app para guardar a versão anterior e manter seus servidores, regras e credenciais.
- **Canais oficiais:** [GitHub — SocksRoute-releases](https://github.com/Dorflex-DD/SocksRoute-releases) · [GitLab — fabioffg/SocksRoute](https://gitlab.com/fabioffg/SocksRoute). Cada versão traz `SHA256.txt` com assinatura digital (`SHA256.txt.sig`), conferida pelo app antes de atualizar.

---

<a name="english"></a>
## English

**SocksRoute v3.1.23** is a routing client for **Windows 10 / 11 (x64)**: add your servers (Socks5, SSH or HTTP), say which destinations go through each one, and turn it on. Everything else keeps using the normal network.

**New in 3.1.23** — SocksRoute checks for updates in the background. Open **Settings → Updates** and click **Download and install** once. After restarting, SocksRoute checks its service version and requests a restart if the service is still running the older version. When upgrading from v3.1.22 or earlier, you may still see the previous confirmation prompt.

- **Rules by destination** — domains, `*.domains`, IPs and whole networks, each through the chosen exit; the first matching rule wins.
- **Several servers** — Socks5, SSH and HTTP, plus the machine's local exits; Automatic mode (by rules) or a single server.
- **Per program**, **TCP and UDP** (with optional QUIC blocking), **DNS** by server, computer or fixed names.
- **Live traffic view**, connections and log, **Test destination**, and a **tray menu** to switch exits without opening the window.
- **Protected credentials**, **backup** with preview and undo, **three looks** (Windows 11 light/dark, Windows 7 Basic, Windows Classic), Portuguese and English.
- **Verified updates** — the app checks the package's digital signature before updating and can roll back to the previous version.

**Download:** [portable .zip](https://github.com/Dorflex-DD/SocksRoute-releases/releases/download/v3.1.23/SocksRoute_v3.1.23_executavel_sem-runtime.zip) · **Requires:** [.NET 11 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/11.0). The screenshots are in Portuguese and use fictitious data; the app also runs in English.

---

### Uso e Licença / License

Aplicativo de uso gratuito, **somente com autorização por escrito do autor**. Não pode modificar, copiar para outras pessoas nem vender. Os Termos de Uso completos vão dentro do zip.
O pedido de autorização é feito por e-mail, como descrito nos Termos de Uso que acompanham o app.
*Free to use only with written authorization from the author; you may not modify, redistribute or sell it.*

© 2024-2026 Fabio Fernando Giacomelli. Todos os direitos reservados.
