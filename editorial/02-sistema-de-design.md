# Sistema de Design

O grid, a tipografia, a cor e o espaço. Uma gramática visual única para o livro
inteiro. Referências de rigor: Monocle (hierarquia), Cereal (espaço), Phaidon
(escala fotográfica), Information is Beautiful (dado).

---

## Formato

- **Trim:** 240 × 290 mm (retrato editorial, largo o bastante para o boi inteiro
  num spread).
- **Grid:** 12 colunas, medianiz de 5 mm.
- **Margens:** superior 22 mm · externa 20 mm · inferior 28 mm · interna 26 mm
  (a interna maior protege o texto da lombada).
- **Baseline:** grade de 6 pt. Todo texto assenta na grade.
- **Fólio:** pé de página externo, 8 pt, numeral old-style. Título corrente na
  página par, seção corrente na ímpar.

O corpo de texto ocupa no máximo **7 das 12 colunas**. As 5 restantes são ar,
legenda ou imagem. O branco é material de construção, não sobra.

---

## Tipografia

Duas famílias. Nada mais.

### Display / Serifada — títulos, aberturas, capitulares
Uma serifada de alto contraste, transicional (referência: *Canela*, *Domaine
Display*, ou fallback *Playfair Display*). Usada em:
- Títulos de capítulo (VERSAL, tracking generoso).
- Capitular *drop cap* de 3 linhas na abertura de corpo (ver Cap. 02, p. 12).
- Citações de destaque.

### Texto / Grotesca — corpo, legendas, dados, infográficos
Uma grotesca neo-humanista (referência: *Söhne*, *Neue Haas Grotesk*, fallback
*Inter*). Usada em:
- Corpo de texto — 9,5/14 pt.
- Legendas — 7,5/11 pt, cor grafite 60%.
- Rótulos de infográfico — 7 pt, VERSAL, tracking +40.
- Título de seção interna — 11 pt VERSAL bold.

**Contraste tipográfico** é a única fonte de "decoração" permitida: serifada grande
contra grotesca pequena. Como no cabeçalho da referência PRO/meat: uma palavra
enorme, o resto minúsculo e organizado.

---

## Escala tipográfica (pt)

| Nível | Fonte | Corpo/Entrelinha | Uso |
|-------|-------|------------------|-----|
| H0 título de parte | Serif | 72 / — | Aberturas de parte |
| H1 título capítulo | Serif | 44 / 48 | Abertura de capítulo |
| H2 seção | Grotesca bold VERSAL | 11 / 14 | Divisões internas |
| Body | Grotesca | 9,5 / 14 | Corpo |
| Caption | Grotesca | 7,5 / 11 | Legendas |
| Label | Grotesca VERSAL | 7 / 9 | Infográfico, eixos |
| Fólio | Grotesca old-style | 8 | Numeração |

---

## Cor

Paleta restrita. A carne fornece o vermelho; o sistema fornece o resto.

| Nome | Hex | Uso |
|------|-----|-----|
| Preto Grafite | `#141414` | Fundos de abertura, Parte I |
| Papel | `#F3EEE3` | Fundo de leitura, Parte II |
| Creme | `#EFE3C6` | Boxes, campos claros |
| Índigo (marca) | `#2400C8` | **Só** na marca do autor e colofão |
| Ouro Editorial | `#B08A3E` | Capitulares, fios, palavra-âncora |
| Carne | `#8E2B2B` | Só fotográfico — nunca como tinta chapada |
| Grafite 60% | `#6B6B6B` | Legendas, texto secundário |

**Regra do índigo:** a cor da marca aparece exclusivamente onde o autor assina —
folha de rosto, bloco do autor, colofão. Nunca contamina o conteúdo. Isso torna
a marca um evento, não um enfeite.

---

## Fios, boxes e elementos

- **Fio-âncora:** filete de 0,5 pt em Ouro Editorial, largura de 24 mm, marca
  fins de capítulo e passagens (ver Cap. 02, p. 19).
- **Box *Entre nós*:** campo Creme, sem borda, respiro interno de 8 mm, rótulo
  **ENTRE NÓS.** em grotesca bold 8 pt.
- **Tabela comparativa:** cabeçalho em duas cores (Creme / Grafite invertido),
  como o quadro Wet Aged × Dry Aged (Cap. 02, p. 18). Zebra proibida; separação
  por espaço, não por linha.

---

## Ritmo de spread — tipos canônicos

Todo spread declara um `TYPE`. O conjunto fechado:

1. **Full Bleed Opening** — foto sangrando + título. Abre parte ou capítulo.
2. **Text / Photo** — coluna de texto contra foto de página inteira.
3. **Infographic** — dado projetado, corpo mínimo.
4. **Comparison** — tabela ou lado-a-lado.
5. **Full Bleed Photo** — respiro fotográfico, legenda discreta.
6. **Passage** — página quase vazia, uma frase, fio-âncora. Fecha o capítulo.

A sequência dentro do capítulo nunca repete o mesmo `TYPE` duas vezes seguidas,
salvo Text/Photo, que é o tecido conjuntivo.
