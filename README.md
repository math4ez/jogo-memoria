# Jogo da Memória

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/pt-BR/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/pt-BR/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript)

Jogo da memória com 16 cartas (8 pares) de ícones de tecnologia: vire duas cartas por vez, encontre todos os pares com o menor número de movimentos e no menor tempo.

## Demonstração

- **Demo ao vivo:** https://math4ez.github.io/jogo-memoria/

![Tela principal do Jogo da Memória](docs/screenshots/tela-principal.png)

![Duas cartas viradas durante a partida](docs/screenshots/cartas-viradas.png)

## O que o projeto faz

- Embaralha 16 cartas (8 pares de ícones de tecnologia: menu, bug, microchip, pasta, arquivo de código, comparação de código, laptop e código).
- Conta os **movimentos** (cada par de cartas viradas conta 1 movimento).
- **Cronômetro** que começa no primeiro movimento e para ao terminar o jogo.
- Avaliação por **estrelas** (3 no início; cai para 2 estrelas acima de 8 movimentos e para 1 acima de 13).
- Cartas erradas viram de volta após ~1 segundo; cartas certas ficam marcadas.
- Botão de **reiniciar** embaralha tudo de novo e zera movimentos, tempo e estrelas.
- Ao completar os 8 pares, abre um modal de **"Parabéns"** com total de movimentos, tempo e avaliação — e botão "De novo?" para jogar outra vez.

## Tecnologias

- **HTML5** e **CSS3** (tabuleiro, cartas, modal, layout responsivo)
- **JavaScript** puro, sem build nem dependências
- **Font Awesome** (ícones das cartas e das estrelas, via kit CDN)

## Como rodar localmente

Não precisa instalar nada — é só HTML, CSS e JS estático.

```bash
git clone https://github.com/math4ez/jogo-memoria.git
cd jogo-memoria
python3 -m http.server 8000
```

Depois abra http://localhost:8000 no navegador. Também funciona abrindo o `index.html` direto no navegador.

> É preciso estar online para carregar os ícones do Font Awesome (kit CDN). Sem ele, as cartas viradas aparecem sem ícone.

## Estrutura de arquivos

```text
jogo-memoria/
├── index.html    # Estrutura: painel de pontos, baralho com 16 cartas e modal final
├── main.css      # Estilos do tabuleiro, das cartas e do modal
├── main.js       # Embaralhar, virar cartas, contar movimentos/tempo/estrelas e modal
└── imagem1.jpg   # Imagem usada como verso das cartas
```

## Limitações e observações

- Os ícones dependem do kit do Font Awesome carregado de CDN externa; se o kit sair do ar, as cartas ficam sem desenho.
- Não há níveis de dificuldade, recorde salvo nem modo multiplayer — é uma partida única contra o relógio.
- A fonte decorativa do `main.css` (`'Black And White Picture'`) não é importada no HTML, então o navegador usa uma fonte genérica.
- Projeto de estudo (commit único, de 2023): sem testes automatizados.

## Licença

© 2026 Matheus Brasil. Todos os direitos reservados. Este código é disponibilizado apenas para visualização no portfólio; não é permitido copiar, usar, modificar ou redistribuir sem autorização prévia.
