# Ways of Seeing — Identidade v4

Aprovada em 13/12/2026, a partir do logo gerado pelo Lucas (`origem/`). O
manual completo está em `brandbook.html` e `ways-of-seeing-brandbook-v4.pdf`.

**A marca:** um olho de faixas em espiral, feito de duas peças idênticas (uma
girada 180°), com um anel hexagonal, uma pupila hexagonal e um hexagrama
unicursal recortado da pupila. É sempre de uma cor só.

**Nome:** WAYS OF SEEING / DIGITAL LABS, em Jost (OFL, `fonts/`), convertido em
contorno. Nome no peso 485 com −0,014 em; subtítulo no peso 490 com +0,147 em.

**Paleta:** a mesma da v3. Ink `#060914` e lunar `#EDEAE2` são a marca;
ultravioleta `#6957FF` e phosphor `#D8FF47` são acentos de interface. O
phosphor só toca a marca no brilho do hexagrama, durante a abertura.

## Peças

| Arquivo | Uso |
|---|---|
| `logo-mark.svg` / `logo-mark-lunar.svg` | marca sobre fundo claro / escuro |
| `logo-lockup-light.svg` / `-dark.svg` | vertical, o logo principal |
| `logo-lockup-horizontal-*.svg` | horizontal, para cabeçalhos |
| `logo-wordmark-*.svg` | só o nome |
| `logo-monochrome-ink.svg` / `-paper.svg` | preto e branco puros, para impressão |
| `favicon.svg`, `favicon-16…512.png`, `apple-touch-icon.png` | ícones; 16 e 32 px usam a redução sem hexagrama (`favicon-small.svg`), 180 a 512 px usam a íris (`icon-iris.svg`) |
| `master-mark.png` / `-transparent.png` | arte com textura, 2048 px |
| `cover-lettered.svg`, `cover-art-only.svg`, `github-org-banner.svg`, `org-banner.png` | capas e banners |
| `wos-intro.js` | a abertura animada, módulo sem dependências |
| `game-intro.html`, `studio-intro.html` | a abertura em página própria (módulo embutido) |
| `game-intro.mp4`, `game-intro-dark.mp4`, `game-intro.gif` | a abertura renderizada, 1080p60 |

## A abertura e as variações

A marca é fixa; a abertura muda de produto para produto. Todas moram em
`wos-intro.js` e tocam ao vivo em `studio-intro.html`; `variacoes.png` mostra
cada uma num quadro característico e no final.

| Variante | O que acontece | Onde |
|---|---|---|
| `classica` (`light`, `dark`) | o olho se constrói: hexagrama, pupila, anel, espiral, nome, piscada | site, estúdio, SDK sem escolha |
| `listras` (`wos`, `bauhaus`) | adesivo sobre listras que correm; as cores saem de registro nos cortes | MOSHMOSHMOSH (bauhaus, em Flutter) |
| `fatias` | tiras que gaguejam a 120 bpm até travar | PICOTE |
| `pixel` (`arcade`, `gb`) | resolve de blocos até o vetor; nome digitado | 170 Créditos (gb), Escape from Leonida (arcade) |
| `queda` | as metades caem, quicam e se fundem | Suika Kush Drop |
| `onda` (`aquario`, `coral`) | sobe de debaixo d'água, distorcida, entre bolhas | Aquário LLM, Escape from Coral Keys (coral) |
| `halo` | raios giram atrás do olho; o hexagrama acende em ouro | Crente Quiz |

```html
<!-- num jogo web, antes do SDK (que traz o módulo embutido) -->
<script>window.WOS_INTRO = { variante: 'pixel', paleta: 'gb' };</script>
<script src="../../sdk/wos.js"></script>

<!-- fora do SDK -->
<script src="wos-intro.js"></script>
<script>WOSIntro.play({ variante: 'fatias' }); // devolve uma Promise</script>
```

Entre 3,6 e 3,9 s. Clique ou tecla pulam; `prefers-reduced-motion` mostra o
quadro final da variante, parado. `autoExit: false` segura a marca no fim e
`WOSIntro.fechar()` a tira (o picote usa isso para esperar o app ficar
pronto); `WOSIntro.seek(ms)` congela um instante (vídeos e brandbook).

Regras (p. 10 do brandbook): fixos a geometria, as proporções, o lockup inteiro
no último quadro e o nome em Jost; livres o fundo, a cor, a textura e o ritmo.
No quadro final a marca fica legível, uma cor por vez.

Os vídeos de cada variação (1080p60) estão no iCloud, em
`Thoth & Son/Ways of Seeing/Marca/Aberturas v4/`.

## Como foi feito

O logo gerado tinha imperfeições de imagem de IA. As faixas foram vetorizadas
depois de tirar a média da imagem com ela mesma girada 180° (a forma é
simétrica: 98% de sobreposição), e o miolo (anel, pupila, hexagrama) foi
redesenhado com geometria exata a partir das medidas do original. Os scripts
estão em `tools/marca/`.
