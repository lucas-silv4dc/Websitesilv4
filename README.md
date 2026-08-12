# Silv4 — Site

Site pessoal. Astro + CSS puro, sem framework de UI e sem build de CSS.

## Rodar

```bash
npm run dev
```

`npm run build` gera o site estático em `dist/`. `npm run preview` serve o build.

## Deploy (Vercel)

A CLI está como devDependency, então não precisa instalar nada global.

```bash
npx vercel login
```

Depois, na raiz do projeto:

```bash
npx vercel --prod
```

Na primeira execução ele pergunta o nome do projeto — o que você responder vira
o subdomínio. Responda `websitesilv4` para ficar `websitesilv4.vercel.app`.
O resto é auto-detectado (framework Astro, build `npm run build`, saída `dist`).

Para trocar o subdomínio depois: Project Settings → General → Project Name.

O `vercel.json` só existe por causa do cache. Os arquivos de `/_astro/*` têm
hash no nome e a Vercel já os cacheia para sempre; o que está em `/media/*` tem
caminho fixo e por padrão revalida a cada visita — 1,4 MB de vídeo pedindo
permissão toda vez. Um dia de cache no navegador, mais uma semana servindo em
stale enquanto revalida. Se trocar o vídeo, a mudança leva até 24 h para chegar
em quem já visitou (ou renomeie o arquivo para propagar na hora).

## Estrutura

```
public/media/      vídeo, poster e thumb já otimizados pra web
raw/               masters pesados (fora do deploy, ignorados pelo git)
src/components/    Hero.astro — a seção de abertura
                   Sobre.astro — "Sobre mim", readout de sistema
                   Historia.astro — narrativa em linha do tempo
                   Habilidades.astro — constelação de ferramentas
                   Crosshair.astro — mira que segue o ponteiro
src/layouts/       Base.astro — <head>, meta tags, OG
src/styles/        tokens.css (design tokens) + global.css (reset)
```

## Design

A hero vem do Figma, em duas pranchetas:
[desktop — node 20:57](https://www.figma.com/design/mZ7Iyblt1AB9qLgrJdHOiP/Site-Futura-Holding?node-id=20-57)
(1920×1080) e
[mobile — node 20:60](https://www.figma.com/design/mZ7Iyblt1AB9qLgrJdHOiP/Site-Futura-Holding?node-id=20-60)
(1080×1920).

O layout usa `--u` (`100vw / --design-w`) como unidade: 1 unidade = 1px na
largura de referência da prancheta. Toda posição do Figma virou porcentagem,
então o desenho escala proporcional em qualquer tela. Abaixo de 900px a
`--design-w` passa de 1920 pra 1080 e valem as coordenadas do node 20:60.

O miolo do card Garagem é medido em `cqw` (% da largura do próprio card), não
em `--u`, pra travar as proporções do Figma (40/423, 20/423, 15/423) em
qualquer tamanho de card. Atenção: `cqw` **não** funciona no próprio elemento
que declara `container-type` — ali resolve contra o container ancestral e cai
no fallback do viewport. Por isso o `border-radius` do card usa `--r-card`.

### Desvio deliberado no mobile

A prancheta mobile é 1080×1920, que é 3× um celular real (um iPhone 15 reporta
393 px CSS). Mapeada 1:1, toda tipografia cai pra ~1/3 do que aparenta no
Figma: num viewport de 375, "AO VIVO" sairia com 6,9 px e o dot com 5,2 px.

Então o mobile foge do desenho em três pontos, de propósito:

- **Menu e Portfolio** têm piso de 15 px e 20 px via `clamp` (o fiel seria
  11,1 px e 13,9 px).
- **Card Garagem** ocupa a largura da moldura de vídeo e ancora pelo rodapé,
  em vez dos 423 px fixos começando em `left: 50%`. A anatomia interna é a
  mesma, ~2,1× maior. A largura tem teto de `48svh` porque em celular deitado
  83% da largura geraria um card de 703×386 que estouraria o topo da tela.
- **Alvos de toque** do menu e do Portfolio são ampliados por um `::before`
  absoluto (`inset: -8px -10px`), pra chegar aos 24 px da WCAG 2.2 sem
  deslocar o texto da posição do Figma.

Fonte: **Gugi** (Google Fonts via `@fontsource`). Importe sempre o subset
latino (`@fontsource/gugi/latin-400.css`) — o bundle completo arrasta ~120
subsets Hangul e leva o CSS de 3 KB pra 488 KB.

## Sobre

Sem prancheta no Figma — desenhado na linguagem que a hero estabeleceu. Gugi no
nome e na tagline, monoespaçada do sistema no readout (custa 0 byte e acerta o
tom de terminal melhor que a Gugi, que é fonte de display).

As barras de skill **não** são caracteres `█`: blocos literais não são lidos por
leitor de tela, não animam e dependem do glifo existir na fonte. Cada barra é um
elemento com `role="meter"` e `aria-valuenow`, e o desenho de blocos vem de uma
`mask-image` de 10 faixas aplicada no trilho — como máscara vale pra subárvore
inteira, trilho e preenchimento ficam segmentados de uma vez só.

O preenchimento é progressive enhancement: sem JS, com `prefers-reduced-motion`
ou sem `IntersectionObserver`, as barras já nascem no valor certo. O JS só
*adiciona* `data-anim` pra então animar do zero quando a seção entra na tela.

Cuidado ao editar: dentro de `.map()` o Astro engole o espaço entre elementos
(igual JSX). Sem os `{' '}` literais, o leitor de tela anuncia "SYSTEMONLINE" e
"CREATIVITY98%". Espaço em branco não vira item de flex, então o `gap` continua
mandando no visual.

## História

Linha do tempo em sete capítulos. `id="historia"`, que é o alvo do link
**História** no menu da hero.

Primeira prosa longa do site, e por isso existe `--font-text` (stack sans do
sistema): Gugi é display e a mono cansa em texto corrido. A coluna de leitura
tem `max-width: 66ch` — 65 caracteres por linha a 1440, dentro da faixa
confortável de 55–75.

A copy é escrita em linhas curtas: cada frase é seu próprio parágrafo (são 60).
Isso é cadência do autor, não acidente de formatação — não junte em blocos. O
espaçamento entre linhas é menor que o entre capítulos justamente pra separar
"batida" de "parágrafo".

A ênfase vem em markdown no próprio dado (`**negrito**`, `*itálico*`) e é
convertida no build por um conversor de duas linhas, com escape de HTML antes.
Para editar a narrativa, mexa nos arrays `capitulos` e `fecho` no frontmatter —
os tipos de bloco são `p`, `destaque`, `brado`, `citacao`, `obras` e `passos`.

## Habilidades

Constelação radial: núcleo, anel de disciplinas, anel de ferramentas. Toda a
geometria é calculada no frontmatter — o cliente não recebe uma linha de JS de
layout, só a interação.

Três decisões que não são óbvias e é melhor não desfazer sem saber por quê:

- **Setores proporcionais à contagem.** IA tem 10 ferramentas e 3D tem 2. Setor
  de tamanho igual espremeria uma coisa e deixaria buraco na outra.
- **Rótulo das ferramentas no eixo radial, não na horizontal.** Cada ferramenta
  tem ~63 unidades de arco, e "AFTER EFFECTS" ocupa ~130 na horizontal. Deitado
  no raio, o comprimento cresce pra fora e a colisão tangencial deixa de
  existir — o que precisa caber passa a ser só a altura da linha. Na metade
  esquerda o texto é girado 180° e ancorado no fim, senão sai de cabeça pra
  baixo.
- **Os nós de disciplina são `<button>` HTML por cima do SVG**, posicionados em
  `%` a partir da mesma geometria. O SVG é `aria-hidden`. Já foram `<g
  role="tab">` e era pior em tudo: foco, área de toque e semântica.

No mobile a constelação não sobrevive (com o viewBox de 1000 unidades a
tipografia das disciplinas cai pra 5,3px): a moldura recorta e amplia só o
núcleo, virando um emblema, e as disciplinas viram chips de 44px. O
`.mapa__svg` precisa de `max-width: none` ali — o reset global tem
`svg { max-width: 100% }`, que trava a ampliação.

Sem JS os cinco painéis ficam visíveis empilhados; o JS é que os transforma em
abas. Vale o mesmo aviso do `{' '}` da seção Sobre.

## Crosshair

Porte em JS puro do componente React/GSAP do ReactBits. O GSAP só era usado pra
tween de opacidade, `set` de x/y e tween de um número com ease — tudo resolvido
em `requestAnimationFrame`. Fica em `Base.astro`, então vale pro site inteiro:

```astro
<Crosshair color="#ffffff" />
<Crosshair color="#dd0a6e" container=".hero" />  <!-- preso a um elemento -->
```

Some em ponteiro grosso (touch), e sob `prefers-reduced-motion` perde a
suavização e o glitch mas continua acompanhando o cursor.

## Mídia

O vídeo da hero é reencodado do master em `raw/`:

```bash
ffmpeg -i raw/hero-master-1080p.mp4 -an -c:v libx264 -crf 30 -preset veryslow \
  -profile:v high -level 4.0 -pix_fmt yuv420p -movflags +faststart \
  public/media/hero.mp4
```

`-an` tira o áudio (o vídeo é decorativo e roda mudo), `-movflags +faststart`
põe o índice no começo do arquivo pra ele começar a tocar antes de baixar
inteiro. WebM/VP9 foi testado e descartado: saiu maior que o H.264.
