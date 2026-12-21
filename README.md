# Labirinto

Jogo de labirinto para navegador, em um único arquivo HTML, sem dependências.

## Jogar

- Netlify: https://mazeaneith.netlify.app
- GitHub Pages: https://aneith10.github.io/maze/maze_game.html

## Como jogar

- Clique no ponto **verde** para começar o nível.
- Mova o mouse pelo labirinto até o ponto **amarelo**.
- Se encostar em uma parede, você volta ao início e precisa clicar no ponto verde de novo.
- Cada nível concluído gera um labirinto novo, maior e mais difícil.
- Nível, tentativas (zeram ao passar de fase) e melhor nível aparecem no topo.

O labirinto é gerado aleatoriamente a cada nível (algoritmo de backtracking).

## Como rodar localmente

Basta abrir o arquivo `maze_game.html` no navegador.

## Como publicar

### Netlify

O jogo está publicado em https://mazeaneith.netlify.app. Para atualizar, envie o `maze_game.html` de novo no painel do Netlify (arraste na aba Deploys).

### GitHub Pages

O jogo está publicado em https://aneith10.github.io/maze/maze_game.html (branch `main`, pasta `/ (root)`). Para atualizar, basta fazer push na branch `main`.
