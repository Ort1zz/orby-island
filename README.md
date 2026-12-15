<div align="center">

<img src="docs/img/banner.png" alt="Orby Island: uma ilha dinâmica para o Windows" width="100%">

<br>

[![Versão](https://img.shields.io/github/v/release/Ort1zz/orby-island?style=for-the-badge&label=vers%C3%A3o&color=fbbf24&labelColor=04051a)](https://github.com/Ort1zz/orby-island/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Ort1zz/orby-island/total?style=for-the-badge&label=downloads&color=8b5cf6&labelColor=04051a)](https://github.com/Ort1zz/orby-island/releases)
[![Windows](https://img.shields.io/badge/Windows-64%20bits-dab2ff?style=for-the-badge&logo=windows&logoColor=white&labelColor=04051a)](#instalar)
[![Rust](https://img.shields.io/badge/feito%20em-Rust-f59e0b?style=for-the-badge&logo=rust&logoColor=white&labelColor=04051a)](#leve-de-verdade)

### [⬇ Baixar a última versão](https://github.com/Ort1zz/orby-island/releases/latest)

A Orby mora no topo da tela. Pare o mouse lá em cima e ela aparece: avisa quando o Claude termina,<br>
pede sua permissão sem você trocar de janela, mostra a música que está tocando, guarda o que você copia,<br>
tira print e grava a tela.

<img src="docs/img/mini.png" alt="A ilha recolhida: parada, com o Claude trabalhando, tocando música e gravando" width="100%">

</div>

---

## ✦ Claude Code ao vivo

<img src="docs/img/claude.png" alt="Pedido de permissão, aviso de que o Claude terminou e a página do Claude" width="100%">

- **Aprovar daqui.** Quando o Claude pede permissão, o pedido aparece na ilha com o comando. Permita, negue ou libere de vez, sem sair do que você está fazendo. Edições chegam com o diff, planos chegam formatados.
- **Sempre de olho.** Enquanto o Claude trabalha, a ilha recolhida mostra o que ele está fazendo e há quanto tempo.
- **Aviso no fim.** Terminou? Chega um cartão com o resumo e o botão **Abrir**.
- **Uso do plano.** Sessão de 5 h e semana, com aviso quando passa de 80% e 95%.
- **Hoje.** A lista das sessões do dia, com botão para copiar o resumo.
- **Modo Foco.** Em tela cheia, os avisos esperam. Quando você sai, chega um resumo do que aconteceu.

## ♪ Tudo a um scroll de distância

<img src="docs/img/paginas.png" alt="Páginas de Música, Ctrl+C, Arquivos e Fale comigo" width="100%">

| | |
|---|---|
| **♪ Músicas** | Capa, controles, volume e a **letra sincronizada** acompanhando a voz. Funciona com Spotify, YouTube Music ou qualquer player do Windows. |
| **⎘ Ctrl+C** | Guarda o que você copia: textos, links, cores, arquivos e prints. Um clique cola de volta onde você estava. |
| **▤ Arquivos** | Solte arquivos na ilha para guardar e arraste de volta para qualquer programa quando precisar. |
| **✦ Fale comigo** | Escreva um pedido e a Orby abre no Claude Desktop, no Claude Code, no Cowork ou na web. Arraste arquivos para anexar. |

## ▣ Prints e gravação

<img src="docs/img/print.png" alt="Ferramenta de print com anotações e barra de gravação" width="100%">

- **Print:** a tecla `PrtSc` congela a tela. Escolha uma área ou uma janela, anote com caneta, seta, retângulo, marca-texto, texto ou borrão, e o print já sai copiado.
- **Gravar:** escolha a área, ligue o som do PC e o microfone e grave em MP4 (720p, 1080p ou tamanho original). O vídeo já fica copiado e entra no histórico do Ctrl+C.

## ⌨ Atalhos

| Ação | Atalho |
|---|---|
| Mostrar a ilha | `Insert` |
| Abrir a Orby | `Ctrl` `Alt` `Espaço` |
| Histórico do Ctrl+C | `Ctrl` `Alt` `V` |
| Permitir / Negar o pedido do Claude | `Ctrl` `Alt` `Y` / `Ctrl` `Alt` `N` |
| Gravar a tela | `Ctrl` `Alt` `R` |
| Esconder a ilha | `Ctrl` `Alt` `O` |
| Print | `PrtSc` |

Todos podem ser trocados em **Ajustes → Atalhos**.

## 🎨 Do seu jeito

- **Botões:** Fliperama (padrão), Clássico ou 3D.
- **Transições** entre as páginas e fundo com céu estrelado 8-bit ou liso.
- **Sua própria Orby:** importe uma folha de sprites e a ilha usa o seu personagem, com as animações dele.
- Tudo com prévia ao vivo, em **Ajustes → Aparência**.

## ⚡ Leve de verdade

A Orby é um programa nativo, escrito em Rust e desenhado direto com Direct2D. Não tem navegador embutido.

| Situação | Memória |
|---|---|
| Escondida | **~3 MB** |
| Recolhida no topo | ~18 MB |
| Painel aberto | ~42 a 49 MB |

<sub>Medido no build de release, escala 100%.</sub>

## Instalar

1. Baixe o `Orby Island_X.Y.Z_x64-setup.exe` na [última versão](https://github.com/Ort1zz/orby-island/releases/latest).
2. Abra o instalador. Se o Windows mostrar o aviso do SmartScreen, clique em **Mais informações → Executar assim mesmo** (o instalador ainda não tem assinatura de código).
3. Pronto. Na primeira vez, a Orby mostra um tour com tudo o que ela sabe fazer.

## Atualizar

A própria Orby avisa na ilha quando sai versão nova. É só clicar em **Atualizar**: o instalador abre com a barra de progresso e ela volta já na versão nova. O que mudou em cada versão está nas [Releases](https://github.com/Ort1zz/orby-island/releases).

---

<div align="center">
<sub>Feito com ✦ pela <b>ORTZLABS</b></sub>
</div>
