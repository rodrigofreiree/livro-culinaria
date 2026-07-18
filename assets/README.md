# Assets

Diretório de mídia do livro **A Arte da Carne**. Este projeto é *asset-referenced*:
o Markdown aponta para arquivos aqui, e a ferramenta de editoração resolve os caminhos
na diagramação final.

## Estrutura

```
assets/
├── brand/          Marca do autor / identidade do livro
│   └── logo-rf.svg          Marca-blob índigo (recriação vetorial de trabalho)
├── author/         Retrato e bio-imagem do autor
│   └── rodrigo-freire-avatar.png   Avatar bitmap / pixel-art (fornecido pelo autor)
└── photography/    Direção fotográfica — placeholders por página
```

## Arquivos fornecidos pelo autor

Dois assets vêm dos anexos do autor e são referenciados no bloco de autor
(`backmatter/03-o-autor.md`) e na colofão:

| Slot | Caminho esperado | Origem |
|------|------------------|--------|
| Marca | `assets/brand/logo-rf.svg` | Logotipo-blob índigo do autor |
| Avatar | `assets/author/rodrigo-freire-avatar.png` | Retrato em pixel-art / bitmap |

`logo-rf.svg` é uma recriação vetorial de trabalho, fiel em cor (Índigo `#2400C8`)
e proporção. Ao integrar o arquivo-mestre original, mantenha o mesmo nome para
preservar as referências. O avatar é bitmap por natureza (pixel-art) e deve ser
usado sem reamostragem — a estética de pixel é intencional.

## Nomenclatura fotográfica

Placeholders de foto seguem `pXX-descricao.jpg`, onde `XX` é a página do spread.
Cada foto tem direção completa (subject / lens / lighting / mood) no Markdown do
capítulo correspondente. Nenhuma foto é decorativa: toda imagem carrega informação.
