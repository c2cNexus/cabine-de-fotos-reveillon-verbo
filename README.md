# Cabine de fotos de Réveillon · Igreja Verbo da Vida

Cabine de fotos no navegador com tema de Ano Novo. Sem login, sem servidor; fechou a página, as fotos somem.

## Funcionalidades
- Abertura com 2027 em faíscas, fogos, reflexo no mar e botão "pular".
- 3 ou 4 fotos; modos Clássico (contagem e pose) e Manual (clique ou espaço).
- 10 papéis, 8 efeitos, luz, grão, texto, data, 28 carimbos, desfazer, limpar e refazer foto.
- Salvar PNG, compartilhar (onde houver suporte) e imprimir 2 tirinhas.
- Sons opcionais, layout responsivo.

## Estrutura
```
cabine-de-fotos-verbo-da-vida/
├── README.md
└── src/
    ├── index.html
    ├── styles.css
    ├── scripts.js
    └── images/   (logos da igreja em .webp)
```

## Como executar
Dentro de `src`, rode `python3 -m http.server 8000` e abra `http://localhost:8000`. Use sempre servidor (localhost ou HTTPS): a câmera e o salvamento da tirinha com logo não funcionam bem abrindo o arquivo direto. Fontes vêm do Google Fonts.

## Sons (opcionais)
Crie `src/sons/` com `obturador-filme.mp3`, `tique.mp3`, `sininho.mp3`, `brilho.mp3`, `cabine-imprimindo.mp3` e `carimbo-macio.mp3`.

## Como trocar textos e imagens
- Textos da página: `index.html`. O ano da abertura está em `gerarCena` (`scripts.js`).
- Poses, ideias de nome, papéis e carimbos: `POSES`, `DICAS`, `PAPEIS`, `CARIMBOS` em `scripts.js`.
- Cores: `:root` em `styles.css`.
- Imagens: coloque em `src/images/` e use `images/nome.webp`. Não há vídeos.

## Antes de publicar
Remova o botão de teste `id="simular"` em `index.html` e o bloco `$('#simular')` em `scripts.js`.

## Logos
Em `src/images/`: `logo-igreja-vertical-branca.webp` (abertura), `logo-horizontal-{branca,azul,preta}.webp` (topo e tirinhas) e `icone-{azul,branco}.webp` (favicon, máquina, câmera, carimbos).

Carimbos ilustrados: `adesivo-*.webp` em `src/images/`. Para trocar, mantenha o nome; para renomear, edite `NOMES_CAR`. Para trocar, mantenha os nomes.

## Carimbos e texto
Toque na tira para carimbar. Arraste para mover; gire pela bolinha ou pela barra "Girar"; P/M/G muda o selecionado. O texto também tem P/M/G. Fontes (licença OFL) embutidas no topo de `styles.css`. Papéis são vetoriais, no objeto `PAPEIS`.
