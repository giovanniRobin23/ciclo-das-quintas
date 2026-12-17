# 🐦 Canivete Suíço do Gio

Um kit gratuito de ferramentas para músicos iniciantes e intermediários, direto no celular e sem precisar de conta — do ciclo das quintas ao afinador, com o **Robin** (passarinho de peito vermelho e palheta na asa) de mascote. App de arquivo único, sem backend e sem dependências, pensado para celular, para compartilhar com amigos músicos e para funcionar offline depois de aberto uma vez. Use o menu **Ferramentas**, sempre visível no canto inferior direito, para pular direto para cada recurso de qualquer ponto da página.

> O repositório e a URL se chamam `ciclo-das-quintas` — é o endereço público do app, pode compartilhar à vontade.

**Site (GitHub Pages):** https://giovannirobin23.github.io/ciclo-das-quintas/

## O que ele faz

- **Disco giratório com graus** — arraste ou toque em um tom para girar o ciclo. Maiores por fora, menores relativos no meio e diminuto por dentro. Os 7 acordes do campo harmônico do tom selecionado ficam acesos com um selinho de grau (I, ii, iii, IV, V, vi, vii°); o resto do disco apaga. Os nomes e selinhos ficam sempre em pé ao girar. Uma legenda embaixo do disco explica o papel de cada grau.
- **Campo harmônico + diagramas de acordes** — toque em qualquer acorde do campo (ou das progressões) para ver o desenho dos dedos no violão: cordas, casas, pestana, cordas soltas (○) e presas (✕). Acordes abertos conhecidos usam o desenho clássico; os demais usam formas móveis com pestana (forma de E ou de A; diminuto móvel com raiz na 5ª corda).
- **Progressões prontas** — I–V–vi–IV, vi–IV–I–V, ii–V–I e outras, já traduzidas para o tom escolhido.
- **Capotraste** — desenhos confortáveis no violão (G, C, D, A, E) e em qual casa vai o capo para soar no tom.
- **Escala pentatônica no braço** — pentatônica maior ou menor do tom selecionado desenhada no braço inteiro (casas 0–12, afinação padrão E A D G B e), com a tônica em destaque.
- **Metrônomo** — 40–220 BPM com slider, botões ±5 e tap tempo; compassos 2/4, 3/4, 4/4 e 6/8 (acentos no 1 e no 4); subdivisão em colcheias; indicador visual do tempo e clique via WebAudio com agendamento preciso.
- **Afinador pelo microfone** — detecção de pitch por autocorrelação com leitura estabilizada (mediana + suavização, histerese na troca de nota e descarte de frames fracos/inconfiáveis, para a nota não ficar pulando), nota mais próxima, desvio em cents com medidor visual e referência das 6 cordas. O áudio é analisado só no aparelho; nada é enviado. A precisão depende do ambiente e do microfone — ambiente silencioso ajuda.
- **Transpor acordes** — cole uma sequência (ex.: `C G Am F`), escolha origem e destino e receba transposta. Aceita sufixos como `m`, `7`, `maj7`, `sus4`, `add9` e baixo com barra (ex.: `G/B`).
- **Transpor cifra inteira** — cole a cifra com acordes sobre a letra e transponha tudo de uma vez, com botão de copiar. Heurística conservadora: só são transpostos os acordes entre colchetes (`[C]amor`) e os tokens de linhas predominantemente de acordes; linhas de letra ficam intactas, mesmo começando com "A" ou "E". Confira o resultado em cifras muito bagunçadas.
- **Treino de ouvido** — ouça a tônica (I) e depois um acorde sorteado do campo harmônico do tom selecionado e adivinhe o grau, com alternativas, placar e botão para ouvir de novo.
- **Treino de graus** — sorteia um tom e um grau ("qual é o V de G?") com alternativas e placar, para memorizar o ciclo.
- **Offline / instalável (PWA)** — service worker + manifest; adicione à tela inicial do celular. Metrônomo, treinos e transposições funcionam offline; o afinador pede permissão de microfone na hora do uso.

## Notas de teoria

O ciclo segue C → G → D → A → E → B → F# → Db → Ab → Eb → Bb → F.
Em F# maior, o vii° é grafado **E#°** (E# soa como F), que é a grafia teoricamente correta do campo harmônico; o diagrama mostra o desenho de F° com essa observação.
No disco, o casamento grau↔segmento é por classe de altura e qualidade, então enarmonias (ex.: Gb do tom de Db aparecendo no segmento F#) recebem o selinho correto.

## Limitações honestas

- Diagramas mostram uma posição por acorde (a mais comum/confortável para iniciante), não todas as inversões e voicings possíveis.
- A transposição usa grafia por sustenido/bemol do tom de destino; pode gerar grafias enarmônicas aceitáveis, nem sempre a "de livro". Campo harmônico e progressões têm grafia correta por tom.
- O afinador é uma ajuda prática, não um afinador profissional: ruído ambiente, cordas velhas e microfones fracos afetam a leitura.
- Os placares dos treinos não persistem entre sessões.

## Como publicar (GitHub Pages)

1. No repositório, abra **Settings → Pages**.
2. Em **Build and deployment → Source**, escolha **Deploy from a branch**.
3. Selecione a branch **main** e a pasta **/ (root)** e clique em **Save**.
4. Em um ou dois minutos o site fica no ar em https://giovannirobin23.github.io/ciclo-das-quintas/

## Estrutura

- `index.html` — o app inteiro (HTML, CSS e JS em um arquivo só)
- `manifest.webmanifest` — manifesto PWA
- `sw.js` — service worker (cache offline)
- `robin.svg` — o mascote Robin (arte original em SVG)
- `icon.svg` / `icon-maskable.svg` — ícones do PWA com o mascote

Sem build, sem dependências: é só servir a pasta.
