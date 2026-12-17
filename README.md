# 🎼 Ciclo das Quintas

Versão web do disquinho físico do ciclo das quintas: um app de arquivo único, sem backend e sem dependências, pensado para celular e para funcionar offline depois de aberto uma vez.

**Site (GitHub Pages):** https://giovannirobin23.github.io/ciclo-das-quintas/

## O que ele faz

- **Disco giratório** — arraste ou toque em um tom para girar o ciclo. Maiores por fora, menores relativos no meio e diminuto por dentro, igual ao disco físico. O tom no topo é a tônica (I); à esquerda fica o IV e à direita o V.
- **Campo harmônico** — os 7 acordes do tom (I, ii, iii, IV, V, vi, vii°) e o relativo menor.
- **Progressões prontas** — I–V–vi–IV, vi–IV–I–V, ii–V–I e outras, já traduzidas para o tom escolhido.
- **Capotraste** — desenhos confortáveis no violão (G, C, D, A, E) e em qual casa vai o capo para soar no tom.
- **Transpor acordes** — cole uma sequência (ex.: `C G Am F`), escolha origem e destino e receba transposta. Aceita sufixos como `m`, `7`, `maj7`, `sus4`, `add9` e baixo com barra (ex.: `G/B`).
- **Modo treino** — sorteia um tom e um grau ("qual é o V de G?") com alternativas e placar, para memorizar o ciclo.
- **Offline / instalável (PWA)** — service worker + manifest; adicione à tela inicial do celular.

## Nota de teoria

O ciclo segue C → G → D → A → E → B → F# → Db → Ab → Eb → Bb → F.
Em F# maior, o vii° é grafado **E#°** (E# soa como F), que é a grafia teoricamente correta do campo harmônico.

## Como publicar (GitHub Pages)

1. No repositório, abra **Settings → Pages**.
2. Em **Build and deployment → Source**, escolha **Deploy from a branch**.
3. Selecione a branch **main** e a pasta **/ (root)** e clique em **Save**.
4. Em um ou dois minutos o site fica no ar em https://giovannirobin23.github.io/ciclo-das-quintas/

## Estrutura

- `index.html` — o app inteiro (HTML, CSS e JS em um arquivo só)
- `manifest.webmanifest` — manifesto PWA
- `sw.js` — service worker (cache offline)
- `icon.svg` / `icon-maskable.svg` — ícones

Sem build, sem dependências: é só servir a pasta.
