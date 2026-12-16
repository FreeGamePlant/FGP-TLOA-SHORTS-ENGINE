# Master Flower — Biblioteca oficial

A engine carrega automaticamente estas imagens:

```text
masterflower/
├── ask/
│   ├── apontando_pra_cima.png
│   ├── braços_cruzados.png
│   ├── normal.png
│   └── segurando_cafe.png
└── silent/
    ├── apontando_pra_cima.png
    ├── braços_cruzados.png
    ├── normal.png
    ├── segurando_café.png
    └── tomando_cafe.png
```

## Comandos de roteiro

- `MASTERFLOWER.OPEN`: mostra o personagem usando a expressão silenciosa normal.
- `MASTERFLOWER.OCULT`: remove o personagem da tela.
- `MASTERFLOWER.DIRECTION: ESC|DIR`: posiciona no canto esquerdo ou direito.
- `MASTERFLOWER.ASK.expressao: segundos`: mostra a expressão da pasta `ask` pelo tempo indicado.
- `MASTERFLOWER.SILENT.expressao: segundos`: mostra a expressão da pasta `silent` pelo tempo indicado; ele permanece visível e calado.
- `DURATION: segundos`: pausa universal enquanto a cena continua, desde que o Master Flower não esteja em modo ASK.

`WHITE.MOMENT.OPEN` e `WHITE.MOMENT.CLOSE` delimitam um flash branco sem duração própria. `GRAFHICA.DURATION` foi removido; blocos gráficos não definem mais o próprio tempo.

Os nomes das expressões não diferenciam maiúsculas/minúsculas e aceitam acentos. A engine normaliza os nomes para localizar o arquivo correspondente.
