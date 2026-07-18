PAGE: 98–99

TYPE:
Text / Photo (Author Block)

SECTION:
Backmatter — O Autor

OBJECTIVE:
Apresentar Rodrigo Freire ao fim da leitura, quando o leitor já confia na voz.
Assinar a obra com a marca do autor e o retrato — sem foto de estúdio, no
registro pessoal e gráfico do próprio autor. Este é o bloco em que a marca-blob
e o avatar em bitmap aparecem juntos.

---

ASSETS
avatar:  assets/author/rodrigo-freire-avatar.svg   (bitmap / pixel-art — placeholder do arquivo do autor: rodrigo-freire-avatar.png)
marca:   assets/brand/logo-rf.svg                  (marca-blob índigo do autor)

TITLE
O Autor

BODY
Rodrigo Freire aprendeu a fazer churrasco antes de aprender o que era a carne — e
passou os anos seguintes corrigindo a ordem.

O que começou como obsessão pelo fogo virou curiosidade pelo que vem antes dele:
a maturação, o músculo, o corte, a escolha. Este livro é o mapa dessa virada — a
tentativa de contar a carne de dentro para fora, com rigor e sem solenidade.

Escreve, cozinha e estuda carne com a mesma teimosia. *A Arte da Carne* é seu
primeiro livro.

CAPTION
Rodrigo Freire.

DESIGN NOTES
- **Avatar (bitmap):** o retrato em pixel-art do autor (`assets/author/
  rodrigo-freire-avatar.svg`, substituível pelo `.png` mestre) ocupa o terço
  superior da página par (98), alinhado à margem interna, largura ~48 mm.
  Renderizar com `image-rendering: pixelated` — a estética de pixel é intencional
  e não deve ser suavizada nem reamostrada. Sem moldura; o próprio grid do pixel
  é o acabamento. Fundo Papel deixa o creme do avatar dialogar com a página.
- **Marca (logo):** a marca-blob índigo do autor (`assets/brand/logo-rf.svg`) no
  canto inferior externo da página ímpar (99), altura ~16 mm, em Índigo `#2400C8`.
  É a assinatura visual — última das três aparições autorizadas do índigo no livro
  (folha de rosto, este bloco, colofão). Nunca aplicar o índigo em outro lugar.
- Avatar (par) e marca (ímpar) enquadram o spread nas diagonais opostas: o rosto
  do autor em cima à esquerda, a marca embaixo à direita, o texto respirando entre
  os dois. O bitmap do avatar e o vetor da marca convivem por contraste — um
  granulado, um limpo — e é essa tensão que dá personalidade à assinatura.
- Corpo em 4 colunas na página 98, ao lado do avatar; "O Autor" em serifada 32 pt
  no topo da página 99.
